# orchestrate-skill

An Agent Skill for Codex and other `SKILL.md`-compatible agents that turns the slash command `/orchestrate` into a master-agent workflow for parallel subagent execution.

This skill helps a master agent decompose a large request into responsibility-scoped subtasks, assign non-overlapping file ownership, dispatch subagents in parallel, and merge their results as they complete.

## Compatibility

`orchestrate-skill` uses the Agent Skills `SKILL.md` format: a skill folder containing a `SKILL.md` file with YAML frontmatter (`name` and `description`).

This repository keeps the installable skill in [`orchestrate-skill/`](orchestrate-skill/). Install that folder, not the repository root.

## Important trigger behavior

The installed skill name is `orchestrate`, and it is intentionally slash-command-only.

It should only trigger when the user starts a message with:

```text
/orchestrate
```

It should not trigger when someone merely says "orchestrate", asks for parallel work, mentions subagents, or describes an orchestration-shaped task in natural language.

## What it does

When triggered, this skill instructs the master agent to:

- Decide whether orchestration is worth the overhead.
- Decompose the request into 2-5 responsibility-scoped subtasks.
- Allocate clear read/write ownership so subagents do not collide.
- Dispatch subagents in parallel with static sibling awareness.
- Stream completed subagent results back to the user.
- Route `needs_input` questions back through the master agent.
- Detect and recover from unexpected file collisions.

## What it does NOT do

- It does **NOT** trigger automatically for normal multi-step tasks.
- It does **NOT** dispatch a single subagent just for ceremony.
- It does **NOT** let subagents coordinate with each other at runtime.
- It does **NOT** replace the master agent's responsibility to decompose, allocate scope, and reconcile results.

## Installation

Install the `orchestrate-skill/` folder into your agent's global skills directory.

### Codex

In Codex, use the skill installer:

```text
Use $skill-installer to install https://github.com/merttcetn/orchestrate-skill/tree/main/orchestrate-skill
```

Or install manually:

```bash
git clone https://github.com/merttcetn/orchestrate-skill /tmp/orchestrate-skill
mkdir -p ~/.codex/skills/orchestrate-skill
cp -R /tmp/orchestrate-skill/orchestrate-skill/. ~/.codex/skills/orchestrate-skill/
```

Restart Codex after installing a new skill.

### Claude Code

```bash
git clone https://github.com/merttcetn/orchestrate-skill /tmp/orchestrate-skill
mkdir -p ~/.claude/skills/orchestrate-skill
cp -R /tmp/orchestrate-skill/orchestrate-skill/. ~/.claude/skills/orchestrate-skill/
```

### Gemini CLI

```bash
git clone https://github.com/merttcetn/orchestrate-skill /tmp/orchestrate-skill
mkdir -p ~/.gemini/skills/orchestrate-skill
cp -R /tmp/orchestrate-skill/orchestrate-skill/. ~/.gemini/skills/orchestrate-skill/
```

In Gemini CLI, verify discovery with `/skills list` or reload with `/skills reload`.

## Usage

Start a request with `/orchestrate` when the work is broad enough to benefit from parallel specialists:

```text
/orchestrate add JWT-based login to the app
```

Good fits include:

- Independent implementation slices such as API, UI, and database work.
- Parallel audits such as security, performance, and accessibility review.
- Broad codebase tasks where ownership can be cleanly split by subsystem.

Poor fits include:

- Small or single-responsibility tasks.
- Sequential work where later steps need earlier results.
- Questions, discussions, or planning-only requests.

## License

[MIT](LICENSE)
