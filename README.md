# Agent Skills

A collection of reusable agent skills compatible with coding agents that support the `SKILL.md` standard (Antigravity, Claude Code, OpenCode, Codex, etc.).

## Available Skills

| Skill | Description | Docs |
|---|---|---|
| `proposal-visual-explainer` | Turn complex, math-heavy, stateful, or AI-authored technical proposals (PRs, RFCs, architecture plans) into faithful, self-contained interactive visual explainers with closed-loop simulation, policy experimentation, and automated verification. | [README](./proposal-visual-explainer/README.md) · [SKILL.md](./proposal-visual-explainer/SKILL.md) |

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
