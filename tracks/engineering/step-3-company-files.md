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

## Why bother with this as an engineer?
These files help AI reason better about product trade-offs, feature decisions, and user impact — especially useful when you're working closely with PM on specs, evaluating build vs buy, or writing technical designs that need to justify user value.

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
2. These files are most useful when working on features with user impact — load them when writing technical specs, evaluating scope, or explaining trade-offs to non-technical stakeholders.

## Tips
- The product-description file is most useful for engineers — it gives AI a clear view of what you're building so it stops suggesting features that already exist.
- The user-persona file helps AI avoid suggesting solutions that would confuse your actual users.
- Update product-description.md when you ship major features.

## Next step
[Load your files into Claude Code →](../../tool-setup/claude-code.md)
