# Engineering Track

This track guides engineers through building 3 types of AI context files in ~30 minutes total. After completing these steps, every AI session you start will already know your stack, your standards, and how you like to work — no re-explaining your architecture or preferences from scratch.

## Before you start

- Have your company's website URL ready (or a short description of what you build)
- Open your AI tool of choice (Claude Code, Cursor, ChatGPT, etc.) in a separate tab
- Steps 1 and 2 are required. Step 3 is optional but useful when working closely with PM on product decisions.

---

## Your 3 steps

### Step 1 — Global Context (~10 min)
**File:** [step-1-global-context.md](./step-1-global-context.md)

Captures your engineering working style: stack preferences, code review philosophy, architecture instincts, testing norms, and what you want AI to avoid doing.

**Output:** `global-context.md` — loaded in every AI session you have, forever.

---

### Step 2 — Project Context (~10–15 min)
**File:** [step-2-project-context.md](./step-2-project-context.md)

Captures your tech stack, repo structure, deployment model, team, and current technical priorities. Includes the "known landmines" section that prevents AI from giving advice that can't work in your environment.

**Output:** `project-context.md` — loaded in AI sessions for this specific codebase or service.

---

### Step 3 — Company Context Files (~15–20 min, optional)
**File:** [step-3-company-files.md](./step-3-company-files.md)

Generates 4 deeper reference files: company overview, user persona, product description, and competitive landscape.

**Output:** 4 markdown files in a `company/` subfolder — useful for technical specs, build-vs-buy decisions, and cross-functional alignment.

---

## Where to save your files

```
~/ai-context/
├── global-context.md          ← your personal style (Step 1)
├── project-context.md         ← your stack/project (Step 2)
└── company/                   ← product context (Step 3)
    ├── company-overview.md
    ├── user-persona.md
    ├── product-description.md
    └── competitive-landscape.md
```

## Next: load them into your AI tool

[Load into Claude Code →](../../tool-setup/claude-code.md)

---

## Tips for Engineers

- **One project-context.md per major codebase.** If you work across multiple services, create one per service in the relevant project directory.
- **Fill in "Known Landmines" honestly.** This is the field that prevents AI from suggesting refactors that would break things you know about but didn't document.
- **Be opinionated in global-context.** Vague preferences ("I like clean code") produce vague suggestions. Specific preferences ("I reject abstractions without at least 3 concrete use cases") produce specific, useful output.
- **Update project-context.md when you make major architectural changes** — new infrastructure, language migrations, new external integrations.
- **Share project-context.md with your team.** Everyone working on the same codebase should be loading the same project context — it's a forcing function for documenting architecture decisions.
