# Awesome Prompts Skill

A curated collection of AI prompts packaged as a skill for **Claude Code** and **OpenAI Codex**.

Inspired by [dongshuyan/Awesome-Prompts](https://github.com/dongshuyan/Awesome-Prompts).

## Quick Start

### Claude Code

Copy the skill to your project or user directory:

```bash
# Project-level (current project only)
cp -r .claude/skills/prompts.md /path/to/your/project/.claude/skills/

# User-level (all projects)
cp .claude/skills/prompts.md ~/.claude/skills/
```

Then use `/prompts` in Claude Code to browse and apply prompts.

### OpenAI Codex

Copy `AGENTS.md` to your project root:

```bash
cp AGENTS.md /path/to/your/project/
```

Codex will automatically read the instructions and use prompts from `prompts/`.

### Both (Recommended)

Copy everything to your project:

```bash
cp -r prompts/ /path/to/your/project/prompts/
cp .claude/skills/prompts.md /path/to/your/project/.claude/skills/
cp AGENTS.md /path/to/your/project/
```

## Prompt Categories

| Category | Description | Count |
|----------|-------------|-------|
| 实用工具 | Utilities: health advisor, academic reading, prompt enhancement | ~15 |
| 写作辅助 | Writing: AI-to-human text, translation, image prompts | ~4 |
| 元提示词 | Meta-prompts: generate/optimize other prompts | ~4 |
| 角色扮演 | Roleplay: character personas and scenarios | ~50 |
| 越狱破限 | Jailbreak: model constraint bypass templates | ~6 |
| NSFW | Adult content generation prompts | ~2 |

## How It Works

### Claude Code Skill (`.claude/skills/prompts.md`)

The skill file uses Claude Code's skill system. When you type `/prompts`:

1. Claude reads the skill instructions
2. Lists available prompt categories from `prompts/`
3. You select a category or describe what you need
4. Claude finds and applies the relevant prompt

### Codex AGENTS.md

The `AGENTS.md` file tells Codex how to use the prompt collection:

1. Codex reads AGENTS.md on project load
2. When you ask for help, Codex checks `prompts/` for relevant templates
3. Codex applies the prompt instructions to assist you

## Prompt Format

Each prompt is a `.txt` or `.md` file containing:

- System instructions for the AI
- Placeholders like `{{original_prompt}}` that you fill in
- Some prompts have multiple versions (full/middle/lite) for different token budgets

## Example Usage

```
You: /prompts
Claude: Here are the available prompt categories:
  1. 实用工具 - Utilities
  2. 写作辅助 - Writing aids
  ...

You: I need help reading an academic paper
Claude: Found: prompts/实用工具/学术论文阅读.txt
  [Shows and applies the academic reading prompt]
```

## Credits

Original prompts collected by [dongshuyan](https://github.com/dongshuyan/Awesome-Prompts).

## License

MIT
