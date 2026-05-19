# Step 3 — Build Your Company Context Files (Optional)

## What this creates
Four structured markdown files that give any AI tool deep company knowledge:
- `company-overview.md` — business model, stage, GTM
- `user-persona.md` — who your users are and what they care about
- `product-description.md` — what you build, features, pricing, roadmap
- `competitive-landscape.md` — competitors, positioning, where you win

## Time required
~15–20 minutes

## What you'll need
- Your completed `project-context.md` from Step 2
- Names of 2–3 competitors (for the competitive landscape)

## Why bother with this step?
`project-context.md` gives a high-level snapshot. These 4 files go deeper — they're especially useful when asking AI to help with PRDs, sales enablement, positioning docs, or user research synthesis.

---

## The Prompt

Copy everything between the `---` lines below and paste it into your AI tool.

---

```
I want to generate 4 structured company context files that I can load into any AI tool. These files will give the AI deep, reusable knowledge about my company, users, product, and competitive landscape.

I'll paste my project-context.md file below. Use it as the starting point — then ask me targeted follow-up questions to fill in any gaps before generating each file.

IMPORTANT INSTRUCTIONS:
- Generate one file at a time, in this order: company-overview → user-persona → product-description → competitive-landscape.
- After generating each file, ask "Does this look right? Any corrections or additions before I continue to the next file?"
- Do NOT ask all questions upfront. Ask only what's missing after reviewing my project context.
- For the competitive-landscape file: ask me to name 2-3 competitors before generating it.
- At the very end, output all 4 files together in one response so I can easily copy-paste each one.

My project-context.md:
[PASTE YOUR project-context.md CONTENT HERE]

---

After reading my project context above, tell me:
1. What you're confident about and will include directly
2. What's missing that you need to ask me before generating file 1 (company-overview)

Then begin.
```

---

## What to do with the output

1. Save each file in a `company/` subfolder next to your other context files:
   ```
   ~/ai-context/
   ├── global-context.md
   ├── project-context.md
   └── company/
       ├── company-overview.md
       ├── user-persona.md
       ├── product-description.md
       └── competitive-landscape.md
   ```
2. For additional personas (e.g., a second user segment), run the user-persona prompt again with a different focus
3. Update competitive-landscape.md when a major competitor shifts positioning

## Tips
- The competitive landscape file is the most valuable for sales, positioning, and roadmap debates — invest time getting it right.
- The user persona file is most valuable for PRD writing, user research synthesis, and prioritization — be specific about pain points.
- These files can be referenced individually (not all at once) — load only what's relevant to the task at hand.

## Next step
[Load your files into Claude Code →](../../tool-setup/claude-code.md)
