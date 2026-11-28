# Kafbit Skills

Open-source, project-agnostic [Agent Skills](https://agentskills.io) for disciplined AI-assisted software engineering. Works with Claude Code, Codex, Cursor, Antigravity, and other agents that support the `SKILL.md` standard.

## Skills

| Skill | Purpose | When to use |
| --- | --- | --- |
| [`engineering-discipline`](skills/engineering-discipline/SKILL.md) | Reusable working style: plan-first execution, simplicity and scope discipline, clean architecture defaults, backward-compatible migrations, comment/spec hygiene, test-layer ownership, privacy in public repositories, and honest verification. | Every coding task. Reference it from your project's `AGENTS.md` so project files stay small and focused on repo-specific rules. |
| [`deslop`](skills/deslop/SKILL.md) | Diff-scoped AI code cleanup and surgical, behavior-preserving refactoring: removes comment slop, defensive boilerplate, type escape hatches, pass-through wrappers, and unnecessary nesting. | Before opening a PR or code review, or when simplifying a messy module. |

## Install

### With the Skills CLI (`npx` / `bunx`)

Install all skills into a project:

```bash
npx skills add kafbit/skills
```

Install a single skill:

```bash
npx skills add kafbit/skills --skill engineering-discipline
npx skills add kafbit/skills --skill deslop
```

Install globally across all projects:

```bash
npx skills add kafbit/skills -g
```

### With Claude Code Plugin Marketplace

```text
/plugin marketplace add kafbit/skills
/plugin install engineering-discipline@kafbit-skills
/plugin install deslop@kafbit-skills
```

## Recommended pairing with `AGENTS.md`

Keep your repository's `AGENTS.md` small (under ~150 lines) and focused only on what is unique to that repository (architecture map, commands, hard domain invariants, links to deep docs). Point agents to `engineering-discipline` for general engineering practices and `deslop` for pre-PR cleanup.

For whole-codebase structural refactors, pair these with [`caldoai/skills` `untangle-codebase`](https://github.com/caldoai/skills).

## License

MIT
