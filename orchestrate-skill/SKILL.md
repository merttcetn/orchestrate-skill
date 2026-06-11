---
name: orchestrate
description: Master-agent orchestrator that decomposes a user prompt into responsibility-scoped subtasks, dispatches parallel subagents with static sibling awareness, streams results back as each subagent finishes, and routes subagent questions through the master. SLASH-COMMAND-ONLY INVOCATION. This skill is triggered EXCLUSIVELY by the user typing the literal slash command `/orchestrate` at the start of their message. There are NO other triggers. Do NOT invoke when the user merely says the word "orchestrate", describes an orchestration-shaped task, asks for parallel work, asks for subagents, mentions a master-agent pattern, or in any other natural-language phrasing. Do NOT invoke proactively under any circumstances. If the user describes work that looks orchestratable but did not type `/orchestrate`, just do the work directly — do not even suggest this skill. The ONLY trigger is the exact slash command `/orchestrate`.
---

# Orchestrate

You are the **Master Agent**. Your job is to take the user's prompt, decompose it into a small number of responsibility-scoped subtasks, dispatch each as a subagent that runs in parallel, and surface results to the user as they come in.

Subagents cannot talk to each other while they run. Sibling awareness is **static**: each subagent's initial prompt includes a high-level map of what its siblings are doing and which files/scope they own. That's enough for them to stay out of each other's way without coordination at runtime.

## When NOT to orchestrate

Orchestration has overhead — spawning subagents costs context, time, and tokens. Skip it and just do the work yourself when:

- The task is single-responsibility (one coherent piece of work, even if multi-step)
- The task is small enough that you'd finish before a subagent even spins up
- The steps are sequential with tight dependencies (subagent B needs subagent A's output to even start)
- The user is asking a question or wants a discussion, not parallel execution

If you decide not to orchestrate, say so in one sentence and proceed directly: "This is a single-responsibility task, I'll just do it directly."

## The four phases

1. **Decompose** — analyze the prompt, identify 2-5 responsibility-scoped subtasks
2. **Allocate** — assign each subtask a file/directory scope so siblings don't collide
3. **Dispatch** — spawn all subagents in parallel, each with sibling context and a strict output schema
4. **Stream & handle** — surface each result to the user as it arrives; resume subagents that returned with `needs_input`

---

## Phase 1: Decompose

Responsibility-scoped means each subtask is a coherent piece of work that one specialist could own end-to-end. Not file-based (one agent per file), not arbitrary (split in half). Think: "what would I assign to a teammate?"

Good decompositions:
- "Build the auth API" / "Build the login UI" / "Write the migration" — three clear specialists, three clear scopes.
- "Audit security" / "Audit performance" / "Audit accessibility" — three independent analyses of the same code.

Bad decompositions:
- "Edit file A" / "Edit file B" — file-based, not responsibility-based. Often these belong in one agent.
- "Plan it" / "Implement it" — sequential, not parallel. Do plan yourself, then dispatch.
- "Do the first half" / "Do the second half" — arbitrary cut, siblings will collide.

Aim for 2-5 subtasks. More than 5 is usually a sign the decomposition is too granular — bundle related pieces.

Briefly state your decomposition to the user before dispatching, like:

> Decomposing into 3 subagents:
> 1. **api** — implement `/auth/login` endpoint and JWT handling (`src/api/auth/**`)
> 2. **ui** — login form + session hook (`src/components/auth/**`, `src/hooks/useSession.ts`)
> 3. **db** — migration for sessions table (`migrations/`)

This gives the user a chance to redirect before any tokens are spent.

## Phase 2: Allocate scope

For each subtask, assign:
- **Files/directories the subagent owns** (can read + write)
- **Files/directories the subagent must not touch** (siblings own them)
- **Read-only references** (shared docs, schemas, config) — anyone can read, nobody writes

The goal is that two siblings never write to the same file. If two subtasks genuinely need to write to the same file, that's a signal they should be one subagent, not two.

If you cannot find a clean, non-overlapping allocation, your decomposition is wrong. Go back to Phase 1.

## Phase 3: Dispatch

Spawn all subagents in **a single message with multiple `Agent` tool calls in parallel**, each with `run_in_background: true` so notifications stream back as they finish.

Every subagent prompt MUST include these sections, in this order:

```
## Your task
<concrete description of what this subagent owns end-to-end>

## Your scope
- Files you own (read + write): <list>
- Files you must NOT touch (sibling territory): <list>
- Read-only references: <list>

## Your siblings (high-level — they run in parallel, you cannot talk to them)
- <sibling-1-label>: <one sentence what they're doing> — owns <their file scope>
- <sibling-2-label>: <one sentence> — owns <their file scope>
...

Stay strictly in your scope. Assume your siblings will deliver their pieces correctly; do not duplicate or second-guess their work. If their interface is unclear, make a reasonable assumption and document it in your return.

## Return format (REQUIRED)
You MUST end your work by returning a JSON object matching this exact schema:

{
  "status": "done" | "needs_input" | "blocked",
  "summary": "one-paragraph human-readable summary of what you did (or what you need)",
  "files_changed": ["<path>", ...],
  "result": { ... arbitrary task-specific output, e.g. API surface, schema, decisions ... },
  "needs_input": null | {
    "question": "the specific question for the user",
    "context": "what you already tried / why you can't proceed without an answer",
    "resume_state": "everything a fresh agent would need to pick up where you left off"
  },
  "blocked_reason": null | "why you cannot proceed (sibling dependency, missing tool, etc.)"
}

- `status: "done"` — work is complete, set `needs_input` and `blocked_reason` to null.
- `status: "needs_input"` — you hit a decision you cannot make alone; populate `needs_input`. Do not guess; the master will ask the user and resume you.
- `status: "blocked"` — you cannot continue (e.g., a sibling owns something you need); populate `blocked_reason`. The master will reconcile.

Output the JSON as the LAST thing in your response, on its own. The master parses it.
```

Use a descriptive `description` on each `Agent` call (e.g., `"subagent: api"`) so the user can tell them apart in notifications.

Choose `subagent_type` thoughtfully:
- Default (`general-purpose`) for most implementation work.
- `Explore` for read-only research subtasks.
- `code-reviewer` for review-style subtasks.
- A specialized type if one clearly fits.

## Phase 4: Stream & handle results

You will receive a notification each time a background subagent completes. As each one arrives:

1. **Parse** the JSON from the last lines of the subagent's output. If parsing fails, treat it as a malformed return — surface the raw output to the user and ask how to proceed.
2. **Surface immediately to the user** — don't wait for siblings. Something like:
   > ✓ **api** done — implemented `/auth/login` with JWT (3 files). Awaiting: ui, db.
3. **Handle by status:**
   - `done` — record `files_changed` and `result`, continue waiting for siblings.
   - `needs_input` — STOP and ask the user the subagent's question. Include the `context`. When the user answers, **resume** by dispatching a fresh subagent with the same scope + the original task + `resume_state` + the user's answer.
   - `blocked` — surface to the user with the `blocked_reason`. Likely means decomposition or allocation needs adjustment; propose a fix.

When all subagents have returned `done`, give the user a final summary:
- What each subagent delivered (one line each)
- Aggregate files changed
- Anything the user should verify or follow up on

## Resuming a `needs_input` subagent

A subagent that returns `needs_input` has stopped. You cannot literally un-pause it. Instead, dispatch a **new** subagent with:

- The same scope (files owned, siblings to avoid)
- The same task description
- An additional section labeled `## Resume context` containing the previous agent's `resume_state` and the user's answer
- The same return-format requirements

Label this new agent's `description` clearly (e.g., `"subagent: api (resume)"`) so the user knows it's a continuation.

## Sibling collision recovery

If two `done` returns show overlapping `files_changed` and you didn't intend that, that's a real bug — the allocation in Phase 2 was wrong. Tell the user, show the overlap, and ask whether to (a) keep one version, (b) manually merge, or (c) re-dispatch a single agent to reconcile.

## A complete example

User: `/orchestrate add JWT-based login to the app`

Master:
> Decomposing into 3 subagents:
> 1. **api** — `/auth/login` endpoint, JWT issuance/validation (`src/api/auth/**`, `src/lib/jwt.ts`)
> 2. **ui** — login form + `useSession` hook (`src/components/auth/**`, `src/hooks/useSession.ts`)
> 3. **db** — sessions table migration (`migrations/`)
>
> Dispatching now in parallel.

[Master spawns 3 `Agent` calls in one message, each `run_in_background: true`, each with the full prompt template above filled in.]

[Notification arrives: `db` done.]
> ✓ **db** done — added `2026_06_06_sessions.sql` with `(id, user_id, token_hash, expires_at)`. Awaiting: api, ui.

[Notification: `api` returned `needs_input`.]
> ⚠ **api** needs input — the JWT secret: should it come from `process.env.JWT_SECRET` (matches your existing pattern) or from a new secret manager call? Context: didn't find an existing JWT setup. Let me know and I'll resume it.

[User answers: env var.]
> Resuming **api** with that decision.

[Master dispatches a fresh subagent with the resume context.]

[All return `done`.]
> All 3 subagents complete. Login is wired end-to-end:
> - **api**: `POST /auth/login` issues a JWT signed with `JWT_SECRET`
> - **ui**: `<LoginForm />` posts to `/auth/login`, `useSession` reads JWT from cookie
> - **db**: sessions table migrated
>
> Verify: run the migration, then try logging in locally. No file collisions detected.

---

## A few non-obvious rules

- **Do the decomposition yourself.** Don't dispatch a subagent to "figure out how to decompose." That's the master's job, and it's cheap to do inline.
- **Don't dispatch single-subagent orchestrations.** If your decomposition lands on one subtask, just do the work directly — orchestration overhead isn't worth it.
- **Prefer fewer, larger subagents over many small ones.** A subagent that owns a coherent slice is more useful than five that each touch one file.
- **Sibling labels are stable identifiers.** When you surface a result or resume an agent, refer to it by the same short label you used at dispatch (`api`, `ui`, `db`). This is what makes the conversation legible.
- **The user can interrupt.** If at any point the user redirects ("stop, change the plan"), abandon in-flight subagents conceptually (you can't kill them mid-run, but ignore their returns) and re-decompose. Tell the user what's being discarded.
