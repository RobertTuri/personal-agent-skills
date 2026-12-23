# Personal Agent Skills

A small collection of reusable [Agent Skills](https://agentskills.io/) for coding assistants.

## Skills

- [oss-contribution](skills/oss-contribution/SKILL.md): A guided workflow for contributing to open-source and shared repositories.

## Install

Copy a skill folder into the skill directory supported by your assistant.

- **Codex:** `~/.codex/skills/oss-contribution/`
- **Claude Code:** `~/.claude/skills/oss-contribution/`

Then invoke it with `$oss-contribution` in Codex or `/oss-contribution` in Claude Code. Claude Code may also load it automatically when the request matches the skill description.