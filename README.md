# SettingContext

A copy-paste framework for product managers and engineers to build structured context files for any AI tool — Claude, Cursor, ChatGPT, or anything else.

**The problem:** Most people start every AI session from zero, re-explaining their role, their product, their preferences. The AI gives generic output because it has no context.

**The fix:** Run through a 30-minute setup once. Generate reusable context files. Load them into your AI tool. Every session now starts informed.

---

## What you get

| File | Purpose | Used in |
|------|---------|---------|
| `global-context.md` | Your personal working style and preferences | Every AI session |
| `project-context.md` | Your company, product, users, and current priorities | Project AI sessions |
| `company-overview.md` | Business model, stage, go-to-market | On demand |
| `user-persona.md` | Who your users are and what they care about | On demand |
| `product-description.md` | Features, value prop, pricing, roadmap | On demand |
| `competitive-landscape.md` | Competitors, positioning, where you win | On demand |

---

## Pick your track

### [Product Manager Track →](./tracks/pm/README.md)
Covers working style, product priorities, user personas, and competitive context. Optimized for PRDs, roadmap decisions, and user research.

### [Engineering Track →](./tracks/engineering/README.md)
Covers stack, architecture instincts, code standards, deployment environment, and technical constraints. Optimized for code assistance, architecture decisions, and technical specs.

---

## How it works

Each track has 3 steps. Every step is a markdown file with one prompt to copy-paste into your AI tool.

```
Step 1  →  Copy prompt  →  Paste into AI  →  Answer questions  →  Save as global-context.md
Step 2  →  Copy prompt  →  Paste into AI  →  Answer questions  →  Save as project-context.md
Step 3  →  Copy prompt  →  Paste into AI  →  Answer questions  →  Save 4 company files
(optional)
```

The AI interviews you with adaptive questions — it infers what it can, offers pre-filled options, and asks only what's still missing. No forms to fill out manually.

**Total time:** ~30 minutes for Steps 1 + 2. Add ~20 minutes for Step 3.

---

## Then load your files into Claude Code

[Claude Code setup guide →](./tool-setup/claude-code.md)

This guide shows you exactly how to wire your generated files into Claude Code's `CLAUDE.md` system — both the global file and per-project files.

---

## Examples

Not sure what "good" looks like? See filled examples before you start:

- [PM global context example](./examples/global-context-pm.md)
- [Engineering global context example](./examples/global-context-eng.md)
- [Project context example (B2B SaaS)](./examples/project-context-saas.md)

---

## Templates

All context files follow consistent templates. If you want to fill them manually instead of using the AI-driven prompts, the blank templates are in [`/templates`](./templates/).

---

## FAQ

**Do I need to use Claude?**
No. The prompts work with any LLM — ChatGPT, Gemini, Claude, etc. The output is plain markdown.

**Can I skip Step 3?**
Yes. Steps 1 and 2 cover 80% of the value. Step 3 is for teams that want deep, reusable company knowledge loaded into every session.

**Can I share these files with my team?**
Yes — that's encouraged. Especially `project-context.md`: commit it to your repo so everyone on the team loads the same context when working in that codebase.

**How often should I update these?**
- `global-context.md`: when your role or working style changes significantly
- `project-context.md`: at the start of each quarter (priorities shift)
- Company files: when major product or market changes happen

**What if I work on multiple projects?**
Run Step 2 once per project. Each project gets its own `project-context.md`. Your `global-context.md` is shared across all of them.
