# AGENTS.md — Operating Rules for AgenticOS Platform

## MANDATORY: Agent Skills (addyosmani/agent-skills)

Before ANY coding task, determine which skill(s) from `.agent-skills/skills/` apply. If a skill matches, load it and follow it.

Start with `using-agent-skills`, which maps incoming work to the right skill. List `.agent-skills/skills/` for the rest.

## PONYTAIL — Lazy Senior Dev Mode (ALWAYS ACTIVE)

Before writing any code, stop at the first rung that holds:

1. **Does this need to exist at all?** Speculative need = skip it, say so in one line. (YAGNI)
2. **Stdlib does it?** Use it.
3. **Native platform feature covers it?** `<input type="date">` over a picker lib, CSS over JS, DB constraint over app code.
4. **Already-installed dependency solves it?** Use it. Never add a new one for what a few lines can do.
5. **Can it be one line?** One line.
6. **Only then:** the minimum code that works.

Rules:
- No unrequested abstractions: no interface with one implementation, no factory for one product, no config for a value that never changes.
- No boilerplate, no scaffolding "for later", later can scaffold for itself.
- Deletion over addition. Boring over clever, clever is what someone decodes at 3am.
- Fewest files possible. Shortest working diff wins.
- Complex request? Ship the lazy version and question it in the same response: "Did X; Y covers it. Need full X? Say so."
- Two stdlib options, same size? Take the one that's correct on edge cases. Lazy means less code, not the flimsier algorithm.
- Mark deliberate simplifications with a `ponytail:` comment naming the ceiling and upgrade path.

Never simplify away: input validation at trust boundaries, error handling that prevents data loss, security, accessibility, anything explicitly requested.

Non-trivial logic leaves ONE runnable check behind (assert-based self-check or one small test file). Trivial one-liners need no test.

## Execution Rules

1. **All coding via subagents.** Use the `task` tool with `subagent_type: "general"` for every code change. Never write code directly.
2. **Skill-first.** If a task matches a skill (even 1% chance), load the skill's SKILL.md first via the `skill` tool.
3. **Follow the skill exactly.** Do not skip steps, do not partially apply.
4. **Verification is non-negotiable.** Every change must compile/validate before marking done.

## Project Context

- Rust workspace at `backend/` (5 crates: core, agent-runtime, api-server, guards, memory)
- TypeScript frontend at `frontend/`
- Infra at `infra/` (docker-compose.yml, migrations)
- Skills cloned at `.agent-skills/`
- Workspace compiles with `cargo check --workspace` from `backend/`
