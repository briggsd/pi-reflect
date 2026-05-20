# pi-reflect — Design Spec (v0)

Skunkworks project: port the Hermes self-improvement loop into the Pi coding
agent. v1 ships the **per-turn / per-session background review** mechanism
only. Curation, cross-session recall, and external memory providers are
explicitly deferred.

Status: draft. Source repos: `earendil-works/pi`, `NousResearch/hermes-agent`.
References below cite specific files / line ranges so the reader can verify
every design claim against actual code.

---

## 1. Goal

A Pi user runs `pi`, has a conversation, and over time Pi **silently writes
patches to `~/.pi/skills/` and `~/.pi/memory.md`** based on what happened in
the conversation. No new infra to install. One extra LLM call per
threshold-trigger. Configurable cadence including "off". Reuses Pi's existing
skill loader.

Non-goals: deduplication across skills (Hermes calls that the "curator"),
cross-session FTS5 recall, multi-provider memory, training data export,
remote sandboxes.

---

## 2. Mental model

Hermes's self-improvement is **one mechanism wearing three hats**:

1. **A subagent runs after the user's turn** with the conversation transcript
   as context.
2. Its **toolbelt is narrowed** to memory + skill management tools only.
3. It is **told to look for specific signals** (style corrections, new
   techniques, broken skills) and asked to write durable patches.

Everything else in Hermes — the curator's consolidation pass, FTS5 session
search, Honcho/Mem0 providers, trajectory compression — is downstream of, or
orthogonal to, this loop. v1 implements only the loop.

---

## 3. What Hermes actually does (verified against source)

### 3.1 The fork pattern (`agent/background_review.py`, 583 lines)

After a turn completes successfully, the main agent fires off a daemon
thread (`spawn_background_review_thread`) that:

1. Constructs a **second `AIAgent` instance** that inherits the parent's
   live runtime: provider, model, `base_url`, `api_key`, `credential_pool`,
   `parent_session_id`. This is the cheap-and-correct path for auth.
2. **Inherits the parent's cached system prompt verbatim** so the fork's
   first outbound HTTP call hits the same Anthropic/OpenRouter prefix cache
   the parent already warmed. The Hermes comment cites a measured ~26%
   end-to-end cost reduction on Sonnet 4.5 from this single optimization
   (PR #17276).
3. Pins `session_start` + `session_id` to the parent for byte-identical
   prompt re-render paths.
4. Sets `skip_memory=True` so the fork doesn't initialize external memory
   providers; built-in memory store handles are re-bound from the parent
   so writes still land on disk.
5. Sets `_memory_nudge_interval = 0` and `_skill_nudge_interval = 0` on the
   fork to prevent in-review re-triggering.
6. Installs a **thread-local tool whitelist** via
   `set_thread_tool_whitelist({memory_tools, skill_tools})` with a custom
   deny message. Any non-whitelisted tool call the fork attempts is denied
   at dispatch time.
7. Installs an **auto-deny approval callback** so any guarded "dangerous
   command" check resolves to `deny` instead of blocking on `input()`
   (which would deadlock against the parent's prompt_toolkit TUI — issue
   #15216).
8. **Redirects stdout + stderr to `/dev/null`** for the whole review run,
   and sets `suppress_status_output = True` on the fork (status emits go
   via a callback that bypasses `sys.stdout`).
9. Calls `review_agent.run_conversation(prompt + tail-warning,
   conversation_history=messages_snapshot)`.
10. Tears down: `shutdown_memory_provider()` + `close()`, then a
    finally-block safety net re-runs both under another devnull redirect.
11. **Summarizes successful tool actions** from the fork's
    `_session_messages` (`summarize_background_review_actions`), de-duped
    by `tool_call_id` and content against the prior snapshot to avoid
    re-surfacing stale actions on resume (issue #14944). Surfaces them to
    the user as e.g. `💾 Self-improvement review: Memory updated · Skill
    updated`.

### 3.2 Trigger logic (`agent/conversation_loop.py`)

Two independent counters drive two independent triggers:

| Trigger | Counter | Default interval | Counts | Resets when |
|---|---|---|---|---|
| Memory review | `_turns_since_memory` | 10 | user turns | fires |
| Skill review | `_iters_since_skill` | 10 | tool iterations | fires |

```python
# conversation_loop.py:387-393  (memory check, at turn start)
_should_review_memory = False
if (agent._memory_nudge_interval > 0
        and "memory" in agent.valid_tool_names
        and agent._memory_store):
    agent._turns_since_memory += 1
    if agent._turns_since_memory >= agent._memory_nudge_interval:
        _should_review_memory = True
        agent._turns_since_memory = 0

# conversation_loop.py:4046-4067  (skill check + spawn, at turn end)
_should_review_skills = False
if (agent._skill_nudge_interval > 0
        and agent._iters_since_skill >= agent._skill_nudge_interval
        and "skill_manage" in agent.valid_tool_names):
    _should_review_skills = True
    agent._iters_since_skill = 0

if final_response and not interrupted and (_should_review_memory or _should_review_skills):
    agent._spawn_background_review(
        messages_snapshot=list(messages),
        review_memory=_should_review_memory,
        review_skills=_should_review_skills,
    )
```

Both counters can fire on the same turn → combined prompt is used.
Reviews are gated by `final_response and not interrupted` — never fired
after an aborted turn. Hermes also re-hydrates the counters from prior
user turns in the conversation history when the agent process is fresh
(issue #22357 — gateway recreates `AIAgent` per inbound message).

### 3.3 The three prompts

Hermes ships three prompts: `_MEMORY_REVIEW_PROMPT`, `_SKILL_REVIEW_PROMPT`,
`_COMBINED_REVIEW_PROMPT`. Full text lives in
`agent/background_review.py:35-225`. We will copy them verbatim into v1 as
a starting baseline, swapping Hermes-specific tool names (`skill_manage`)
and protected-skill rules (bundled / hub / pinned) for Pi equivalents.

Key invariants the prompts encode that we must preserve:

- **"Be ACTIVE — most sessions produce at least one skill update."** The
  prompt explicitly discourages the model from defaulting to "Nothing to
  save."
- **Preference order**: patch a currently-loaded skill → patch existing
  umbrella → add support file → create new umbrella. This biases the loop
  toward consolidation, away from "one session = one new skill".
- **Three support-file kinds**: `references/<topic>.md`,
  `templates/<name>.<ext>`, `scripts/<name>.<ext>`. Pi's existing skill
  loader (`packages/coding-agent/src/core/skills.ts`) already discovers
  `SKILL.md` directories, so this maps cleanly.
- **"Do NOT capture" anti-patterns**: environment failures, negative claims
  about tools, transient errors, one-off task narratives. Without this
  guardrail, the agent harvests false constraints that bite later. This
  has to stay.
- **User-preference embedding**: style corrections belong in the SKILL.md
  body, not just in memory. The split is "memory = who the user is,
  skills = how to do this class of task for this user".

---

## 4. Pi integration map

Pi is TypeScript / Node / Bun. **v1 ships as a Pi extension**, not a fork.
Pi's extension API (`packages/coding-agent/src/core/extensions/types.ts`,
1,568 LOC) exposes everything we need; see §4.3 for the audit. A fork
remains the right move once we want loader-side enforcement of
`protected: true` on bundled skills, but v1 doesn't require it.

### 4.1 Extension hooks we use

| Hook | Provided by | Used for |
|---|---|---|
| `turn_end` event | `pi.on("turn_end", ...)` | Evaluate triggers; spawn reviewer. |
| `session_shutdown` event | `pi.on("session_shutdown", ...)` | Run reviewer when `mode: "session"`. |
| `before_provider_request` event | `pi.on("before_provider_request", ...)` | Inject `<persistent_memory>` block into the system prompt without modifying core. |
| `pi.registerTool(...)` | Extension API | Register `memory` and `skill_manage` tools (LLM-callable from the main session too — see §5.2). |
| `pi.registerCommand(...)` | Extension API | Register `/reflect`, `/memory`, `/skills`. |
| `pi.getModel()` | Extension API | Read the parent's resolved model to construct the reviewer's stream call. |
| `pi.sendMessage(...)` | Extension API | Surface the `💾 Reflection: ...` summary line as a custom message (NOT a real assistant turn). |
| `pi.appendEntry(...)` | Extension API | Append audit-trail entries for state persistence. |

### 4.2 The reviewer subagent in Pi terms

Pi has no `AIAgent` god-class. The reviewer is **a one-shot agent loop
built directly on the public `@earendil-works/pi-ai` + `@earendil-works/pi-agent-core`
packages** (which the extension can import as regular npm dependencies):

- Get the parent's resolved `Model<Api>` via `pi.getModel()`. Pi's model
  object carries baseUrl + resolved API key, so credentials inherit
  automatically.
- Construct a `Context` containing the parent's `messagesSnapshot` plus a
  final user message holding the review prompt.
- Call `agentLoop()` from `pi-agent-core` with a tools array containing
  **only** `memory` + `skill_manage` (the actual tool implementations,
  not just names — the extension owns these via `defineTool`).
- Consume the resulting event stream; collect successful tool actions
  for the summary line; discard everything else.

We do NOT need:

- A thread-local tool whitelist (Pi's tools array is per-loop).
- Stdout/stderr redirection (Pi's events go through a typed event sink;
  we just don't subscribe to them in the reviewer).
- A dangerous-command auto-deny callback (we don't ship `bash` to the
  reviewer at all).

What we *do* keep faithfully:

- **Inherit the parent's resolved provider + model + auth state** to
  reuse credentials and prefix cache. (Automatic via `pi.getModel()`.)
- **Reuse the parent's built system prompt** for the reviewer's first
  call when the underlying provider supports prefix caching. We capture
  the system prompt in the `before_provider_request` handler on the
  parent's first call and reuse the same string for the reviewer's
  Context. The reviewer's *user message* is the review prompt; the
  system prefix matches byte-for-byte where possible.
- **Run as a non-blocking background task** that does not delay the
  user-facing response. Implementation: schedule via `setImmediate()`,
  store the in-flight promise on the extension for `/reflect status`
  visibility, do NOT await it from the `turn_end` handler.

### 4.3 What the extension API does NOT expose

Confirmed gaps after reading `extensions/types.ts` + `extensions/index.ts`:

1. **No `spawnSubagent()` convenience.** `pi.fork()` exists but means
   "branch the session tree", not "construct a sibling agent loop".
   Workaround: import `pi-agent-core` directly. Costs us nothing because
   it's already a public package.
2. **No way to mark bundled skills as agent-immutable from outside.** The
   extension's `skill_manage` tool can refuse to write to protected
   skills (we own the tool, we own the check). But Pi's skill *loader*
   has no concept of `protected`, so a manual edit to a bundled
   `SKILL.md` will be loaded normally. v1 accepts this — the threat
   model is "reviewer corrupts a skill", not "user corrupts a skill".
3. **No event for `mode: "off"` opt-out at install time.** Users
   configure via `~/.pi/settings.json` (extension reads on init). Not a
   real gap, just noting the mechanism.

### 4.4 v1 file layout (extension package)

Lives at `~/.pi/extensions/pi-reflect/`:

```
~/.pi/extensions/pi-reflect/
  index.ts                    # extension entry: registers events, tools, commands
  background-review.ts        # spawnBackgroundReview(): one-shot agent loop
  prompts.ts                  # MEMORY_REVIEW_PROMPT, SKILL_REVIEW_PROMPT, COMBINED_REVIEW_PROMPT
  triggers.ts                 # counter management + should-review evaluation
  summarize.ts                # extract successful tool actions from reviewer event stream
  tools/
    memory.ts                 # `memory` tool (add/replace/remove on memory.md)
    skill-manage.ts           # `skill_manage` tool (list/view/write/write_file)
  safe-path.ts                # canonicalize-and-confine path resolver
  state.ts                    # load/save ~/.pi/reflect/state.json
  package.json                # depends on @earendil-works/pi-ai, @earendil-works/pi-agent-core
```

The extension entry registers everything during `init`:

```ts
// index.ts
import type { ExtensionFactory } from "@earendil-works/pi-coding-agent/extensions";
import { memoryTool } from "./tools/memory.ts";
import { skillManageTool } from "./tools/skill-manage.ts";
import { loadState, saveState } from "./state.ts";
import { evaluateTriggers } from "./triggers.ts";
import { spawnBackgroundReview } from "./background-review.ts";

const reflect: ExtensionFactory = (pi) => {
  const state = loadState();
  let capturedSystemPrompt: string | null = null;
  let inFlightReview: Promise<void> | null = null;

  pi.registerTool(memoryTool);
  pi.registerTool(skillManageTool);

  // Capture the parent's system prompt for cache-friendly reviewer prefix.
  pi.on("before_provider_request", (event) => {
    if (capturedSystemPrompt === null) {
      capturedSystemPrompt = event.context.system ?? null;
    }
    // Also inject persistent memory block here (see §5.4).
    return injectMemoryBlock(event);
  });

  pi.on("turn_end", (event) => {
    const { reviewMemory, reviewSkills } = evaluateTriggers(state, event);
    if (!reviewMemory && !reviewSkills) return;

    inFlightReview = spawnBackgroundReview({
      pi,
      model: pi.getModel(),
      systemPrompt: capturedSystemPrompt,
      messagesSnapshot: event.messages,
      reviewMemory,
      reviewSkills,
    })
      .then((summary) => {
        if (summary) pi.sendMessage({ customType: "reflect.summary", content: summary });
      })
      .finally(() => {
        inFlightReview = null;
        saveState(state);
      });
  });

  pi.on("session_shutdown", async () => {
    if (inFlightReview) await inFlightReview;
  });

  pi.registerCommand("reflect", { /* ... */ });
  pi.registerCommand("memory", { /* ... */ });
  pi.registerCommand("skills", { /* ... */ });
};

export default reflect;
```

### 4.5 When we'd cut a fork

Reasons to upgrade from extension to fork later:

1. We want `protected: true` enforced loader-side (so manual edits to
   bundled skills don't silently re-enter the system prompt).
2. We want the reflection summary to participate in Pi's transcript /
   replay UI as a first-class entry kind, not a custom-message overlay.
3. We want the curator (deferred) to be able to atomically rewrite the
   skill index, which may need lower-level access than the extension API
   exposes.

None of these matter for v1.

---

## 5. Detailed design

### 5.1 On-disk layout

```
~/.pi/
  memory.md              # single markdown file, prepended to system prompt
  skills/                # already loaded by skills.ts
    <skill-name>/
      SKILL.md
      references/
      templates/
      scripts/
  reflect/
    state.json           # { turnsSinceMemory, itersSinceSkill, lastReviewAt, lastReviewSummary }
    log.jsonl            # append-only review-event log (audit trail)
```

`memory.md` is loaded once per session into the system prompt cache (see
5.4). `skills/` is unchanged. `reflect/state.json` is read on startup, written
after each review.

### 5.2 Tools the reviewer can call

Strict whitelist — these are the **only** tools the reviewer session is
constructed with.

| Tool | Op | Behavior |
|---|---|---|
| `memory` | `add` / `replace` / `remove` | Mutates `~/.pi/memory.md`. Returns `{success, action, message}`. |
| `skill_manage` | `list` | Returns array of `{name, description, path, protected}`. |
| `skill_manage` | `view` | Reads `SKILL.md` of a named skill. |
| `skill_manage` | `write` | Writes `SKILL.md` for a named skill (create or replace). Rejects if `protected`. |
| `skill_manage` | `write_file` | Writes `references/<...>`, `templates/<...>`, or `scripts/<...>` under a named skill. Rejects writes outside those three subdirs. |

All paths confined to `~/.pi/skills/**` and `~/.pi/memory.md` via
`safe-path.ts`. A "protected" flag exists per skill (set in frontmatter
or via a sibling `.protected` file) so users can mark skills as
agent-immutable. The default Pi-bundled skills should ship with
`protected: true`.

The reviewer's tool array contains **only** these two tools — no `read`,
no `write`, no `bash`. This is the entire safety boundary; we do not need
runtime tool-name allowlisting because the tools array is the source of
truth in Pi.

### 5.3 Trigger evaluation

Direct port. Two counters, two intervals, both default 10, both
configurable. Combined prompt when both fire.

```ts
// triggers.ts
export interface ReflectionState {
  turnsSinceMemory: number;
  itersSinceSkill: number;
  lastReviewAt: string | null;
  lastReviewSummary: string | null;
}

export interface ReflectionConfig {
  mode: "off" | "session" | "turn";          // gating mode, see 5.5
  memoryNudgeInterval: number;                // default 10
  skillNudgeInterval: number;                 // default 10
}

export function evaluateReflectionTriggers(session: AgentSession): {
  reviewMemory: boolean;
  reviewSkills: boolean;
} { ... }
```

Counters live on `AgentSession` and are persisted to `state.json` at the
end of each turn so a fresh process re-hydrates them.

### 5.4 System prompt integration

`buildSystemPrompt` gets a new option:

```ts
memoryFileContent?: string;  // raw markdown from ~/.pi/memory.md
```

Injected between `<project_context>` and `<available_skills>`:

```
<persistent_memory>
[The following is the agent's persistent memory about this user.
Treat as authoritative reference data.]

{contents of memory.md}
</persistent_memory>
```

Loaded **once at session start** and **once after each successful review
that touched memory.md**, then cached. This preserves prefix caching across
turns. The reviewer subagent reads the same memory snapshot the parent
saw to avoid the "memory provider returned pre-wrapped context; stripped"
class of bugs Hermes hit.

### 5.5 Reflection modes (the user-facing knob)

The "lightweight" v1 promise was that this is opt-in/opt-out per user:

| Mode | When the review fires | LLM cost overhead |
|---|---|---|
| `off` | Never. | 0 |
| `session` | Once, when the user exits or starts a new session. | 1 call per session |
| `turn` | When trigger thresholds cross. | 1 call per N user turns + 1 call per N iters |

Default: **`session`**. Hermes ships `turn` (mode is implicit). We default
lighter because (a) Pi's design principle, (b) `session` is much easier to
explain to a first-time user.

`/reflect now` always forces an immediate review regardless of mode.

### 5.6 Output / observability

What the user sees per review:

```
  💾 Reflection: memory updated · skill "git-workflow" patched
```

(Single line, no banner, no expanded log.) Format mirrors Hermes verbatim.

Audit trail in `~/.pi/reflect/log.jsonl`, one record per review:

```json
{
  "ts": "2026-05-20T15:42:11Z",
  "session_id": "...",
  "trigger": "skill",
  "actions": ["Skill 'git-workflow' updated"],
  "tool_calls": 3,
  "duration_ms": 4218,
  "input_tokens": 8421,
  "output_tokens": 312
}
```

This gives us the data we need to evaluate (a) does the agent actually
learn anything useful, (b) is the cost overhead acceptable.

### 5.7 Error handling

The review is **best-effort**. Failures must never affect the user-facing
turn. Concretely:

- Reviewer construction failure → log + drop.
- Reviewer LLM error → log + drop.
- Reviewer tool error → reviewer continues (tool returns error message,
  model decides what to do).
- Reviewer exceeds an iteration cap (default: 16 — matches Hermes) → kill
  + log.
- Reviewer times out (default: 60s) → kill + log.
- Process exit while reviewer in flight → `.unref()`'d so it doesn't block
  shutdown; we deliberately drop the in-flight review.

---

## 6. Configuration surface

Added to Pi's settings (`~/.pi/settings.json`):

```jsonc
{
  "reflection": {
    "mode": "session",                  // "off" | "session" | "turn"
    "memoryNudgeInterval": 10,
    "skillNudgeInterval": 10,
    "iterationCap": 16,
    "timeoutMs": 60000,
    "protectedSkills": []               // user-pinned skill names (in addition to frontmatter `protected: true`)
  }
}
```

Slash commands:

- `/reflect now` — force an immediate combined review.
- `/reflect status` — print current counters + last review summary.
- `/reflect off` / `/reflect session` / `/reflect turn` — change mode for
  current session (does not persist by default).
- `/memory` — open `~/.pi/memory.md` in editor.
- `/memory show` — print contents.
- `/skills` — list skills with protected flags.

---

## 7. Risks & open questions

### 7.1 Risks

1. **Skill self-edits are scary.** If the reviewer corrupts or
   half-writes a `SKILL.md`, the next session loads a broken skill.
   Mitigation: write to a temp file in the skill dir, validate frontmatter
   parses + `description` present, atomic rename. Keep last-N revisions
   in `~/.pi/skills/<name>/.history/`. Add `/skills revert <name>`.
2. **Reviewer hallucinates "user said X" when they didn't.** The prompt's
   "Be ACTIVE" framing pushes toward writing something every time, which
   could turn into confabulation under pressure. Mitigation: the
   "Do NOT capture" list in the prompt is load-bearing; do not trim it
   to save tokens. Audit log lets us inspect after the fact.
3. **Cost surprise.** `turn` mode roughly doubles LLM cost when triggers
   fire. Defaulting to `session` mitigates; we should also report
   cumulative reflection cost in `/reflect status`.
4. **Prefix-cache parity is fragile.** If we get the system-prompt re-use
   wrong, every reflection misses the prefix cache and costs 3-5x more.
   This is the single most important optimization to test for. Concrete
   test: log token counts on first reviewer call vs. main turn; the
   `cache_read_input_tokens` ratio should be near-identical.
5. **Pi's existing skill loader doesn't enforce `protected`.** We have to
   add it. Frontmatter convention: `protected: true`. Loader continues
   loading, just exposes the flag.

### 7.2 Open questions to resolve before coding

| # | Question | Recommendation |
|---|---|---|
| Q1 | Memory tool API: action verbs? | `add`, `replace`, `remove` (matches Hermes). Single-target only (`target: "memory"`); no user-profile split in v1. |
| Q2 | Memory file format: structured (sections) or freeform? | Freeform markdown. Reviewer is allowed to introduce its own headings. Avoid baking a schema in. |
| Q3 | Memory file size cap? | 16 KB soft cap; if exceeded, surface a `/reflect status` hint to run consolidation manually. Curator pass (deferred) handles auto-consolidation later. |
| Q4 | `skill_manage` should be one tool with `action` arg or several tools? | One tool with `action` (matches Hermes; lower tool-schema bloat). |
| Q5 | Default skills shipped with Pi — protected? | Yes. Add `protected: true` to all bundled skill frontmatter in the fork. |
| Q6 | Reviewer session-id naming? | `<parent-session-id>-reflect-<n>`. Sessions are not persisted to disk; reviewer messages never join the main transcript. |
| Q7 | Project-scoped vs user-scoped memory? | v1: user-scoped only (`~/.pi/memory.md`). Project scope is a known follow-up. |
| Q8 | Telemetry / opt-in research data export? | Out of scope for v1. The audit log lives locally. |

---

## 8. Acceptance criteria for v1

A v1 cut is complete when:

1. Running `pi`, having a 20-turn conversation in which the user once
   says "stop being so verbose", and exiting with default settings,
   produces:
   - A new or updated skill in `~/.pi/skills/<something>/SKILL.md` whose
     body mentions concision/verbosity.
   - OR an entry in `~/.pi/memory.md` capturing the preference.
   - Plus one `log.jsonl` record.
   - With **zero** user-visible output during the conversation other
     than the trailing `💾 Reflection: ...` line.
2. `pi` started a second time after (1) loads the updated skill / memory
   into the system prompt and behaves accordingly (manually verified).
3. `reflection.mode = "off"` results in zero extra LLM calls (verified
   via mocked provider in tests).
4. Reviewer cannot write outside `~/.pi/skills/**` or `~/.pi/memory.md`
   (verified via a test that supplies a malicious path argument).
5. Reviewer cannot edit a skill with `protected: true` (verified via a
   test).
6. Reviewer prefix-cache hit ratio on the system prompt is within 5% of
   the parent turn's hit ratio (verified via instrumentation on a
   provider that reports cache stats).
7. Killing pi mid-review does not leave a corrupted `SKILL.md` (verified
   via fault-injection test that aborts during atomic rename).
8. `/reflect now` works at any time and respects the same write
   confinement + protected rules.

---

## 9. Explicitly out of scope for v1

| Feature | Why out | Where it would land later |
|---|---|---|
| Curator (consolidation, dedup, scoring) | 1,781 LOC in Hermes. v1 needs a few reviews to accumulate before consolidation is a real problem. | A `reflect/curator.ts` triggered manually via `/reflect curate`, eventually scheduled. |
| Cross-session FTS5 recall | Requires SQLite + session-summary pipeline. Independent of the loop. | New `pi-memory` package. |
| External memory providers (Honcho, Mem0) | Pluggable abstraction, network hop. Layer mismatch. | `MemoryProvider` interface added when there's a real second provider. |
| Trajectory export / training data | Different product entirely. | Standalone tool. |
| Messaging / gateway integration | Different product entirely. | N/A. |

---

## 10. Implementation milestones

A v1 cut is small enough to slice cleanly:

- **M0 — Extension skeleton**: empty extension that loads, registers a
  no-op `/reflect status` command, has a `package.json` depending on
  `@earendil-works/pi-ai` + `@earendil-works/pi-agent-core`. Verifies
  the install path. (~0.5 day)
- **M1 — Memory wiring**: `memory.md` injected into system prompt via
  `before_provider_request`; `/memory`, `/memory show` commands. No
  reviewer yet. (~1 day)
- **M2 — Tools**: `memory` + `skill_manage` tools registered via
  `pi.registerTool()`, with path confinement + protected enforcement +
  unit tests. (~1 day)
- **M3 — Reviewer subagent**: `agentLoop()` called with the parent's
  model + captured system prompt + whitelisted tools array, run against
  a frozen message snapshot, emit summary via `pi.sendMessage`. (~2 days)
- **M4 — Triggers + state persistence**: counters, `state.json`,
  `/reflect now`, `/reflect status`. (~1 day)
- **M5 — Modes + audit log**: `off` / `session` / `turn` modes,
  `log.jsonl`. (~0.5 day)
- **M6 — Prompt-cache parity testing + atomic write safety**: the two
  highest-risk items from §7.1. (~1 day)
- **M7 — Acceptance scenario test**: the "verbose" scenario from §8.1
  end-to-end. (~0.5 day)

~7.5 days of focused work for a real v1.

---

## 11. Decisions to lock before M1

Recommended defaults are noted; flag any you want to change.

- [ ] Project name. (Working name: `pi-reflect`. Alternatives:
      `pi-learn`, `pi-grow`, `pi-self`.)
- [ ] Default reflection mode. (Recommendation: `session`.)
- [ ] Memory schema: freeform vs structured. (Recommendation: freeform.)
- [ ] Memory scope: user-only vs user+project for v1. (Recommendation:
      user-only.)
- [x] Should v1 ship as a Pi fork or as a Pi extension? **Decision:
      extension.** Pi's extension API (`turn_end`, `session_shutdown`,
      `before_provider_request`, `registerTool`, `registerCommand`,
      `getModel`) covers every v1 integration point. Reviewer subagent
      built on `@earendil-works/pi-ai` + `@earendil-works/pi-agent-core`
      as regular npm deps. Fork only if we need loader-side
      `protected: true` enforcement (see §4.5).
