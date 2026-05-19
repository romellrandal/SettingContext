# Step 2 — Build Your Project Context File

## What this creates
A `project-context.md` file with your company, product, users, team structure, and current priorities. This gets loaded in every AI session within a specific project so the AI always has the right context.

## Time required
~10–15 minutes

## What you'll need
- Your company's website URL
- Any internal docs you can share: strategy doc, OKRs, product roadmap, PRD, pitch deck, org chart — the more you provide, the less you'll need to answer manually

---

## The Prompt

Copy everything between the `---` lines below and paste it into your AI tool.

---

```
You are helping me build a project context file for my AI tools. This file tells the AI about the company I work at, the product I own, the users we serve, and what I'm focused on right now. It will be loaded into AI sessions so I never have to re-explain the basics.

Your job is to research, extract from any docs I share, interview me only for what's still missing, and then generate a filled version of the template below.

IMPORTANT INSTRUCTIONS:
- Do NOT ask all questions at once. Ask 2-3 at a time, wait for my answers, then continue.
- Research first, ask second — use every source available before asking me to fill gaps manually.
- Offer pre-filled options (A / B / C) where the answer is likely one of a few common patterns.
- Flag every field where you're inferring (vs. confirmed) so I can correct it.

STEP 1 — Ask for docs and URL upfront:

Ask me these two things before doing anything else:

1. "What's your company's website URL?"
2. "Do you have any internal docs you can paste or upload? (e.g. strategy doc, OKRs, product roadmap, PRD, pitch deck, org chart) — share whatever you're comfortable with. The more context you give me, the fewer questions I'll need to ask."

Wait for my response before continuing.

STEP 2 — Deep research (if URL provided):

If I gave a URL, research the company thoroughly before asking any questions. Look at:
- The main website (product pages, pricing, about, blog, changelog)
- LinkedIn (company size, growth, recent hires, job postings — these reveal priorities)
- Crunchbase or PitchBook (funding stage, investors, revenue signals)
- G2, Capterra, or Trustpilot (how users describe the product and its pain points)
- Recent news, press releases, or podcast appearances
- Any public job descriptions (reveal tech stack, team structure, strategic bets)

After researching, present a structured summary:
"Here's what I found about [Company]. Confirm or correct anything before I continue:
- Industry & category: ...
- Company stage & size: ...
- Product: ...
- Target customer: ...
- Business model: ...
- What I couldn't find and need to ask you about: ..."

STEP 3 — Extract from shared docs:

If I shared any internal documents, extract everything relevant before asking follow-up questions. Tell me what you extracted and what's still missing.

STEP 4 — Targeted follow-up questions only:

Only ask about gaps that research and docs couldn't fill. Cover:
- Who the product is for (primary and secondary personas, technical level, B2B vs B2C)
- Current product phase (0-to-1 / scaling / mature)
- The metric I own and what "good" looks like
- My top priority this quarter and the biggest challenge or blocker
- Team structure — my role, who I work with, how decisions get made
- Strategic bets — what we're betting on this year and what "winning" looks like

STEP 5 — Generate the filled template:

Once you have enough, generate the full template below. Do not leave blank fields.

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

Begin with Step 1 — ask for the URL and any docs.
```

---

## What to do with the output

1. Review the generated file — confirm the inferred fields are accurate
2. The "Open Questions" section is yours to own — fill it with the things you want AI help on
3. Save as `project-context.md` in the same folder as your `global-context.md`
4. See [examples/project-context-saas.md](../../examples/project-context-saas.md) to compare against a well-populated example

**If you're using Claude Code, wire it in now:**
```bash
# Run this from inside your project directory
cp ~/ai-context/project-context.md ./CLAUDE.md
```
Then verify it worked — open Claude Code inside your project and ask: *"What product am I building and who are the users?"*

## Tips
- One project context file per product or workstream — if you work across multiple, run this once for each.
- Update it at the start of each quarter — priorities change, and stale context is worse than no context.
- Be specific about the "Biggest current challenge" — this is often where AI can help the most.

## Next step
[Step 3 — Build Your Company Context Files (Optional) →](./step-3-company-files.md)
