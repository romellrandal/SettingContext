# Using Your Context Files with Claude Code

Claude Code loads context from `CLAUDE.md` files — one global file loaded in every session, and one per project directory loaded when you're working in that folder. This guide shows you how to wire your generated context files into that system.

## How Claude Code handles context

| File location | When it loads | What to put there |
|---------------|--------------|-------------------|
| `~/.claude/CLAUDE.md` | Every session, always | Your `global-context.md` content |
| `[project-root]/CLAUDE.md` | When Claude Code is run inside that folder | Your `project-context.md` content + references to company files |

---

## Step 1 — Wire your global context

Copy the contents of your `global-context.md` into `~/.claude/CLAUDE.md`:

```bash
# Create the directory if it doesn't exist
mkdir -p ~/.claude

# Copy your global context into CLAUDE.md
cp ~/ai-context/global-context.md ~/.claude/CLAUDE.md
```

Or open `~/.claude/CLAUDE.md` in any editor and paste the contents manually.

**Verify it works:**
Open Claude Code in any folder and ask: *"What do you know about how I like to work?"*
It should summarize your working style from `global-context.md`. If it doesn't, check that the file is at `~/.claude/CLAUDE.md`.

---

## Step 2 — Wire your project context

In your project root, create or edit `CLAUDE.md` and paste your `project-context.md` contents:

```bash
# From inside your project directory
cp ~/ai-context/project-context.md ./CLAUDE.md
```

If you want to include company context files without duplicating their content, use Claude Code's `@file` reference syntax inside `CLAUDE.md`:

```markdown
# Project Context — [Product Name]

[paste project-context.md content here]

---

## Company Context
For deeper company knowledge, see:
@company/company-overview.md
@company/user-persona.md
@company/product-description.md
@company/competitive-landscape.md
```

Then copy your company context files into the project:

```bash
mkdir -p company
cp ~/ai-context/company/*.md ./company/
```

**Verify it works:**
Open Claude Code inside your project directory and ask: *"What product am I building and who are the users?"*
It should reflect your `project-context.md`. If it doesn't, confirm `CLAUDE.md` exists in the project root.

---

## Recommended folder structure

```
[project-root]/
├── CLAUDE.md                  ← project-context.md content + @file references
└── company/
    ├── company-overview.md
    ├── user-persona.md
    ├── product-description.md
    └── competitive-landscape.md

~/.claude/
└── CLAUDE.md                  ← global-context.md content
```

---

## Tips

- **Keep global and project context in separate files** — don't merge them into one. The separation matters: global context is about you, project context is about the work.
- **Use `@file` references over pasting** — if company files are long, referencing them keeps your project `CLAUDE.md` scannable and lets you update them independently.
- **For multiple projects** — each project directory gets its own `CLAUDE.md`. Your global `~/.claude/CLAUDE.md` is shared across all of them.
- **Check what Claude knows** — if behavior ever feels off, ask Claude: *"What context files are you loading?"* It will tell you what it sees.
- **Version control your project CLAUDE.md** — commit it to the repo so teammates get the same context automatically when they work in the same codebase.
