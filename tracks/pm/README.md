# PM Track

This track guides product managers through building 3 types of AI context files in ~30 minutes total. After completing these steps, every AI session you start will already know who you are, what you're building, and how you like to work.

## Before you start

- Have your company's website URL ready (or a short description of what you build)
- Open your AI tool of choice (Claude, ChatGPT, Gemini, etc.) in a separate tab
- Steps 1 and 2 are required. Step 3 is optional but strongly recommended.

---

## Your 3 steps

### Step 1 — Global Context (~10 min)
**File:** [step-1-global-context.md](./step-1-global-context.md)

Captures your personal working style: communication preferences, decision-making approach, output format preferences, and what you want AI to avoid doing.

**Output:** `global-context.md` — loaded in every AI session you have, forever.

---

### Step 2 — Project Context (~10–15 min)
**File:** [step-2-project-context.md](./step-2-project-context.md)

Captures your company, product, users, team structure, and current quarterly priorities.

**Output:** `project-context.md` — loaded in AI sessions for this specific project or workstream.

---

### Step 3 — Company Context Files (~15–20 min, optional)
**File:** [step-3-company-files.md](./step-3-company-files.md)

Generates 4 deeper reference files: company overview, user persona, product description, and competitive landscape.

**Output:** 4 markdown files in a `company/` subfolder — used on-demand for PRDs, positioning docs, user research, and roadmap debates.

---

## Where to save your files

```
~/ai-context/
├── global-context.md          ← your personal style (Step 1)
├── project-context.md         ← your product/company (Step 2)
└── company/                   ← deep context (Step 3)
    ├── company-overview.md
    ├── user-persona.md
    ├── product-description.md
    └── competitive-landscape.md
```

## Next: load them into your AI tool

[Load into Claude Code →](../../tool-setup/claude-code.md)

---

## Tips for PMs

- **Update project-context.md every quarter.** Priorities shift — stale context gives you stale suggestions.
- **The "What to Avoid" field in global-context is your highest-leverage edit.** Be brutally specific about what bad AI responses look like to you.
- **Use company context files selectively.** Don't load all 4 at once — load only what's relevant to the task (e.g., load user-persona.md when writing a PRD, competitive-landscape.md when working on positioning).
- **Share project-context.md with your team.** It becomes a living document everyone can reference when writing AI prompts for the same product.
