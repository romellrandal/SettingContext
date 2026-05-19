# Contributing

Contributions are welcome. This framework is designed to grow with real usage — the best improvements come from people who've run through the prompts and found gaps.

## What's worth contributing

- **New tracks** — e.g., a Design track, a Data Science track, or a Founder track
- **New tool-setup guides** — e.g., Cursor, ChatGPT, Gemini (see existing format in `/tool-setup/claude-code.md`)
- **Better examples** — more realistic filled examples for different roles, industries, or company stages
- **Improved prompt files** — if a step prompt produced weak output, share what you changed and why
- **New templates** — e.g., a `team-norms.md` template for engineering teams, or a `product-strategy.md` template for PMs

## What's not worth contributing

- Generic improvements that don't come from lived experience using the framework
- Adding tool-specific syntax to output templates (output files must stay tool-agnostic)
- Bloating prompt files with more questions — shorter, adaptive prompts outperform exhaustive ones

## How to contribute

1. Fork the repo
2. Create a branch: `git checkout -b add-design-track` or `git checkout -b improve-pm-step2-prompt`
3. Make your changes following the conventions below
4. Open a pull request with a short description of what you changed and why

## Conventions

### Prompt files
- One fenced code block per step file — the copy-paste block. No "copy section A then B."
- Prompts must instruct the LLM to ask questions in batches of 2-3, not all at once
- Prompts must use pre-filled A/B/C options where the answer is likely one of a few patterns
- End every prompt with "Begin now" or equivalent — don't leave the user wondering how to start

### Templates
- Section headers only — no instructions or help text inside templates
- Field labels should be terse noun phrases, not questions
- Every template should be fillable by AI output — no fields that require human-only knowledge

### Examples
- All names, companies, and details must be fictional
- Examples must be fully populated — no blank fields, no placeholder text
- Each example should demonstrate what "specific" looks like — generic examples defeat the purpose

### Tool-setup guides
- Structure: Overview → Global setup → Project setup → Verification step → Tips
- Include a concrete verification step (a specific prompt to type and what good output looks like)
- Keep tool-specific — don't try to cover multiple tools in one guide
