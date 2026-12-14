# my-skills

Personal collection of reusable AI coding agent skills (compatible with Codex, Claude Code, and Antigravity skill conventions). Each skill lives in its own folder with a `SKILL.md` instruction file and optional `agents/` or `references/` assets.

## Skills Included

| Skill | Purpose |
| :--- | :--- |
| **[ai-code-review](./ai-code-review/SKILL.md)** | Reviews a diff since a fixed point across three independent axes: Spec Compliance, Engineering Standards, and Defensive Security. |
| **[collaborate-with-me](./collaborate-with-me/SKILL.md)** | Collaboration guardrails for planning, debugging, deployment, migrations, credentials, and explicit real-vs-mock state tracking. |
| **[elementor-compatible-webpage](./elementor-compatible-webpage/SKILL.md)** | Builds a single self-contained HTML webpage structured for deterministic conversion into editable WordPress Elementor Containers and Widgets. |
| **[frontend-visual-qa](./frontend-visual-qa/SKILL.md)** | Guides visual QA, workflow ergonomics, responsive layout checks, and UI consistency reviews for web and desktop interfaces. |
| **[html-to-next](./html-to-next/SKILL.md)** | Converts static HTML/CSS prototypes into reusable Next.js components and pages while preserving visual fidelity. |
| **[pr-readiness](./pr-readiness/SKILL.md)** | Pre-PR handoff checklist covering docs, dead-code cleanup, build/lint/test verification, secrets/PII scanning, and self-review. |

## Usage

Clone this repository and copy or symlink the desired skill folders into your agent's skills directory (for example `~/.codex/skills/`, `~/.claude/skills/`, or `~/.gemini/config/skills/`):

```bash
git clone https://github.com/newesp/my-skills.git
```

Each skill folder contains a `SKILL.md` with YAML frontmatter (`name` and `description`) so compatible agents can discover and load it automatically.

## License

MIT