# claude-mine

My personal Claude setup: prompts, agents, skills, and workflows.

## Structure

- **`CLAUDE.md`** — Global instructions, coding preferences, and response style rules.
- **`.claude/agents/`** — Custom Claude Code subagents (`<agent-name>.md`).
- **`.claude/skills/`** — Reusable Claude Code skills (`SKILL.md` + supporting files).

## Usage

### Global `CLAUDE.md`
Back up your existing file if needed, then copy `CLAUDE.md` to your global Claude directory or project root:

```bash
cp ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak 2>/dev/null || true
cp CLAUDE.md ~/.claude/CLAUDE.md
```

### Agents
Copy any agent definition into your personal or project agents directory:

```bash
cp .claude/agents/<agent-name>.md ~/.claude/agents/
```

### Skills
Copy any skill folder into your personal or project skills directory:

```bash
cp -r .claude/skills/<skill-name> ~/.claude/skills/
```