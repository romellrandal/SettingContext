# Step 2 — Build Your Project Context File

## What this creates
A `project-context.md` file with your company, product, users, team structure, and current priorities. This gets loaded in every AI session within a specific project so the AI always has the right context.

## Time required
~10–15 minutes

## What you'll need
- Your company's website URL (or a paste of the homepage/about copy if you'd rather not share it)
- A rough sense of your current quarter's priorities

---

## The Prompt

Copy everything between the `---` lines below and paste it into your AI tool.

---

```
You are helping me build a project context file for my AI tools. This file tells the AI about the company I work at, the product I own, the users we serve, and what I'm focused on right now. It will be loaded into AI sessions so I never have to re-explain the basics.

Your job is to interview me and then generate a filled version of the template below.

IMPORTANT INSTRUCTIONS:
- Start by asking for my company's website URL. If I provide one and you can browse it, infer as much as you can and then confirm your understanding before asking follow-up questions.
- If I don't provide a URL (or you can't browse), ask me to paste a short description of the company and product.
- Do NOT ask all questions at once. Ask 2-3 at a time, wait for my answers, then continue.
- After each batch of answers, summarize what you've learned and flag any gaps before moving on.
- Offer pre-filled options (A / B / C) where the answer is likely one of a few common patterns.

START by asking:

"What's the URL for your company's website? I'll use it to infer your industry, product category, and company stage, then ask targeted follow-up questions."

After I respond, do the following:
1. If I gave a URL: Summarize what you infer about the company (industry, stage, product, customer type). Ask me to confirm or correct.
2. If no URL: Ask me for a 2-3 sentence description of what the company does and who it's for.

Then continue the interview covering:
- Who the product is for (primary and secondary personas, technical level, B2B vs B2C)
- Current product phase (0-to-1 / scaling / mature)
- The metric I own and what "good" looks like
- My top priority this quarter and the biggest challenge or blocker
- Team structure — my role, who I work with, how decisions get made
- Strategic bets — what we're betting on this year and what "winning" looks like

Once you've collected enough to fill the template below, generate it fully populated. Flag any fields where you're inferring rather than working from something I told you explicitly.

---
TEMPLATE TO FILL:

# Project Context — [Product Name]

## Company
- Name:
- Stage:
- Industry:
- Business model:
- Company size:

## Product
- Product name:
- Category:
- Core value proposition:
- Current phase:

## Users
- Primary persona:
- Secondary persona:
- Key job-to-be-done:
- Typical user frustration today:

## Team
- My role:
- Team size and composition:
- Key stakeholders:
- Decision-making process:

## Current Focus
- This quarter's top priority:
- Key metric I own:
- Biggest current challenge:

## Strategic Context
- Main bets / themes:
- Known constraints:
- What "winning" looks like in 12 months:

## Open Questions
- Things I'm still figuring out that AI should help me think through:
---

Begin by asking for the company URL.
```

---

## What to do with the output

1. Review the generated file — confirm the inferred fields are accurate
2. The "Open Questions" section is yours to own — fill it with the things you want AI help on
3. Save as `project-context.md` in the same folder as your `global-context.md`
4. See [examples/project-context-saas.md](../../examples/project-context-saas.md) to compare against a well-populated example

## Tips
- One project context file per product or workstream — if you work across multiple, run this once for each.
- Update it at the start of each quarter — priorities change, and stale context is worse than no context.
- Be specific about the "Biggest current challenge" — this is often where AI can help the most.

## Next step
[Step 3 — Build Your Company Context Files (Optional) →](./step-3-company-files.md)
