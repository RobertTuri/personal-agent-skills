# Personal Agent Skills

A small collection of reusable [Agent Skills](https://agentskills.io/) for coding assistants.

## Skills

- [oss-contribution](skills/oss-contribution/SKILL.md): A guided workflow for contributing to open-source and shared repositories.

- [learn-while-building](skills/learn-while-building/SKILL.md): An explicit opt-in learning mode for understanding software decisions and practising the reasoning behind what you build.

## Install

Copy a skill folder into the skill directory supported by your assistant.

- **Codex:** `~/.codex/skills/<skill-name>/`
- **Claude Code:** `~/.claude/skills/<skill-name>/`

Invoke a skill by its name in your assistant. For example, use `$oss-contribution` or `$learn-while-building` in Codex, or `/oss-contribution` or `/learn-while-building` in Claude Code. Claude Code may also load skills automatically when a request matches their descriptions.
