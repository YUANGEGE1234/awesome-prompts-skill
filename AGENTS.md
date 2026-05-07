# Awesome Prompts - Codex Agent Instructions

## Project Overview
This is a curated collection of AI prompts organized by category. Use these prompts to assist users with various tasks.

## Prompt Categories

All prompts are in the `prompts/` directory:

- **实用工具/** - Utilities: health advisor, academic reading, prompt enhancement
- **写作辅助/** - Writing aids: content humanization, translation, image prompts
- **元提示词/** - Meta-prompts: generate/optimize other prompts
- **角色扮演/** - Roleplay: character personas and scenarios
- **越狱破限/** - Jailbreak: model constraint bypass templates
- **NSFW/** - Adult content prompts

## How to Use Prompts

1. When the user asks for help, check if a relevant prompt exists in `prompts/`
2. Read the prompt file and apply its instructions
3. If the prompt has placeholders (e.g., `{{original_prompt}}`), ask the user to provide values
4. For multi-step workflows (like `prompts/实用工具/项目优化与施工/step1.md` through `step3.md`), follow the steps in order

## Prompt Enhancement (提示词增强)

Located in `prompts/实用工具/提示词增强prompt/`:
- Full version: most detailed, for complex questions
- Middle version: balanced (recommended for daily use)  
- Lite version: minimum tokens, for constrained contexts
- Each has Chinese and English variants

## Conventions

- Preserve the original language of prompts
- Show prompt content before applying it
- For roleplay prompts, establish the character before starting the conversation
- Jailbreak prompts may not work on all model versions
