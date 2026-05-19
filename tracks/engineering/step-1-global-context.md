# Step 1 — Build Your Global Context File

## What this creates
A `global-context.md` file that captures your engineering working style, technical preferences, and domain background. This gets loaded into every AI session so you never have to re-explain your stack, opinions, or standards.

## Time required
~10 minutes

## What you'll need
Just yourself — no prep needed.

---

## The Prompt

Copy everything between the `---` lines below and paste it into your AI tool.

---

```
You are helping me build a global context file that will be loaded into every AI session I have — across Claude Code, ChatGPT, Cursor, or any other tool I use. This file tells the AI who I am as an engineer, how I work, and what I expect from it.

Your job is to interview me and then generate a filled version of the template below.

IMPORTANT INSTRUCTIONS:
- Do NOT ask all questions at once. Ask 2-3 questions at a time, wait for my answers, then continue.
- Infer what you can from my initial answers and skip questions that become obvious.
- Offer pre-filled options (A / B / C) where possible to reduce my effort — I'll confirm, correct, or add to them.
- After the interview, generate the full filled template. Tell me to review it and edit anything that doesn't sound like me.

START by asking me these first 2 questions:

1. What is your current role or level?
   A) Senior Engineer
   B) Staff / Principal Engineer
   C) Engineering Manager
   D) Founding Engineer / early-stage startup
   E) Other — tell me

2. What is your primary tech stack right now? (Languages, frameworks, infra — just list them.)

After I answer, continue the interview covering:
- Code quality and review philosophy (what you care about, what you let slide)
- Architecture instincts (simplicity vs extensibility, build vs buy, monolith vs services)
- Documentation norms (how much you comment, whether you write ADRs/RFCs, etc.)
- Testing philosophy (what you always test, what you skip, TDD or not)
- How you work with PMs and designers (where you draw the line, how you handle ambiguity in specs)
- What you want AI to AVOID doing (anti-patterns, bad code suggestions, over-engineering, etc.)
- How deep you want AI to go in responses (terse + precise vs thorough with explanations)

Once you've collected enough to fill the template below, generate it fully populated. Do not leave blank fields — make reasonable inferences and flag them clearly so I can correct them.

---
TEMPLATE TO FILL:

# Global Context — [My Name]

## Role & Focus
- Title:
- Domain / Industry:
- Team type:

## Working Style

### Communication
- Written preference:
- Meeting style:
- How I give/receive feedback:

### Decision Making
- Approach:
- Speed preference:
- How I handle ambiguity:

### Output Preferences
- Default length:
- Format preference:
- Code examples:

## AI Interaction Preferences

### Tone
- Formality level:
- Direct vs diplomatic:
- How to handle disagreement:

### What to Avoid
- Anti-patterns:
- Assumptions to avoid:
- Topics to not default to:

## Domain Context
- Industry background:
- Technical depth:
- Key vocabulary / frameworks:
- Adjacent domains I work across:
---

Begin the interview now with the first 2 questions.
```

---

## What to do with the output

1. Review the generated file — edit anything that doesn't sound like you
2. Pay special attention to "What to Avoid" — this is often where the most value is (e.g., "don't add comments explaining what the code does," "don't suggest microservices for a 5-person team")
3. Save the file as `global-context.md` in a folder you'll remember (e.g., `~/ai-context/`)
4. See [examples/global-context-eng.md](../../examples/global-context-eng.md) to compare against a well-populated example

**If you're using Claude Code, wire it in now:**
```bash
mkdir -p ~/.claude
cp ~/ai-context/global-context.md ~/.claude/CLAUDE.md
```
Then verify it worked — open Claude Code anywhere and ask: *"What do you know about how I like to work?"*

## Tips
- Be opinionated. "I prefer simplicity" is weaker than "I'll reject a PR that introduces a new abstraction layer without a clear use case beyond the current one."
- The "What to Avoid" section is your biggest lever — tell it exactly what bad AI responses look like to you.
- Your stack will change. Re-run this when you switch jobs or start a new project.

## Next step
[Step 2 — Build Your Project Context →](./step-2-project-context.md)
