# Belief Diagnostics

An Agent Skill for a reflective, adaptive interview about the foundational beliefs that guide your life.

Belief Diagnostics explores conscious beliefs and tentative assumptions behind your worldview, including the universe, knowledge, ethics, autonomy, control, destiny, identity, relationships, money, meaning and risk. It asks one question at a time, adapts to your answers, and helps you distinguish your own beliefs from possible interpretations.

Choose whether you want to simply uncover beliefs or also examine and challenge them. When you are ready, review a context-rich map of your beliefs and optionally save a private record. Public sharing is separate and opt-in.

This is a tool for self-reflection rather than a psychological diagnosis, persuasion technique or substitute for professional support.

## Use in Claude

1. Download the skill folder containing `SKILL.md` and `references/question-bank.md`, and ZIP the folder as `belief-diagnostics-skill/`.
2. Enable code execution if required, then upload the ZIP through Claude's Skills settings. See the [official custom skills guide](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).
3. Start a new conversation with a prompt like: **"Use Belief Diagnostics to help me understand the beliefs I live by."**

For [Claude Code](https://code.claude.com/docs/en/skills), copy the skill folder into `~/.claude/skills/` or a project's `.claude/skills/`, and invoke `/belief-diagnostics-skill`.

The skill needs no external APIs or executable scripts. It never saves or publishes responses by default; the host service's privacy and retention settings still apply.

## Contents

- [SKILL.md](SKILL.md) — interview behavior and output format.
- [Question bank](references/question-bank.md) — suggested prompts and adaptive follow-ups.
