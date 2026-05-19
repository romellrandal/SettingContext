# Step 1 — Build Your Global Context File

## What this creates
A `global-context.md` file that captures your personal working style, preferences, and domain background. This gets loaded into every AI session so you never have to re-explain yourself.

## Time required
~10 minutes

## What you'll need
Just yourself — no prep needed.

---

## The Prompt

Copy everything between the `---` lines below and paste it into your AI tool.

---

```
You are helping me build a global context file that will be loaded into every AI session I have — across Claude, ChatGPT, or any other tool I use. This file tells the AI who I am, how I work, and what I expect from it.

Your job is to interview me and then generate a filled version of the template below.

IMPORTANT INSTRUCTIONS:
- Do NOT ask all questions at once. Ask 2-3 questions at a time, wait for my answers, then continue.
- Infer what you can from my initial answers and skip questions that become obvious.
- Offer pre-filled options (A / B / C) where possible to reduce my effort — I'll confirm, correct, or add to them.
- After the interview, generate the full filled template. Tell me to review it and edit anything that doesn't sound like me.

START by asking me these first 2 questions:

1. What is your current role or title? 
   A) Senior / Lead PM
   B) IC Product Manager
   C) Head of Product / VP
   D) Founder with product responsibilities
   E) Other — tell me

2. What industry or domain are you working in right now?

After I answer, continue the interview covering:
- Communication style (async vs sync, how I write, how I like to receive feedback)
- Decision-making approach (how I handle data vs intuition, speed vs deliberateness)
- How I prefer AI to format responses (length, bullets vs prose vs tables)
- What I want AI to AVOID doing (anti-patterns, bad assumptions, defaults I hate)
- My technical depth (so the AI knows how detailed to get on technical topics)
- Any key vocabulary or frameworks I use that the AI should be fluent in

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
2. Pay special attention to "What to Avoid" — this is often where the most value is
3. Save the file as `global-context.md` in a folder you'll remember (e.g., `~/ai-context/`)
4. See [examples/global-context-pm.md](../../examples/global-context-pm.md) to compare against a well-populated example

**If you're using Claude Code, wire it in now:**
```bash
mkdir -p ~/.claude
cp ~/ai-context/global-context.md ~/.claude/CLAUDE.md
```
Then verify it worked — open Claude Code anywhere and ask: *"What do you know about how I like to work?"*

## Tips
- Be specific. "I prefer bullets" is weaker than "I prefer bullets for options and short prose for 'why' explanations."
- The "What to Avoid" section is your biggest lever — tell it exactly what annoys you about generic AI responses.
- You can re-run this prompt anytime to update your context as your role evolves.

## Next step
[Step 2 — Build Your Project Context →](./step-2-project-context.md)
