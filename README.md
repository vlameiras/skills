# Agent Skills

A collection of reusable agent skills compatible with coding agents that support the `SKILL.md` standard (Antigravity, Claude Code, OpenCode, Codex, etc.).

## Available Skills

| Skill | Description | Docs |
|---|---|---|
| `visual-explainer` | Turn complex, math-heavy, stateful, or hard-to-follow technical subjects (PRs, RFCs, proposals, existing systems, algorithms, state machines, or policies) into faithful, self-contained interactive visual explainers with live simulation, parameter experimentation, and automated verification. | [README](./visual-explainer/README.md) · [SKILL.md](./visual-explainer/SKILL.md) |

## Installation

Install with the Skills CLI:

```bash
npx skills add vlameiras/skills
```

Or copy/symlink a skill folder into your agent's skills directory:

- **Project-local:** `.agents/skills/<skill-name>`
- **Global (shared):** `~/.agents/skills/<skill-name>`
- **Antigravity:** `~/.gemini/config/skills/<skill-name>`
- **Claude Code:** `~/.claude/skills/<skill-name>`
- **OpenCode:** `~/.config/opencode/skills/<skill-name>`
