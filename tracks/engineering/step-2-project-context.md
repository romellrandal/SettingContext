# Step 2 — Build Your Project Context File

## What this creates
A `project-context.md` file with the technical architecture, team structure, deployment environment, and engineering priorities for your project. This gets loaded in every AI session within a specific project so the AI already knows your stack and constraints.

## Time required
~10–15 minutes

## What you'll need
- Your company's website URL
- Any docs you can share: architecture diagrams, RFC docs, ADRs, technical roadmap, system design docs, runbooks — the more you provide, the less you'll need to answer manually

---

## The Prompt

Copy everything between the `---` lines below and paste it into your AI tool.

---

```
You are helping me build a project context file for my AI tools. This file gives the AI the technical and organizational context it needs to be genuinely useful on my project — stack, architecture, team, constraints, and current priorities.

Your job is to research, extract from any docs I share, interview me only for what's still missing, and then generate a filled version of the template below.

IMPORTANT INSTRUCTIONS:
- Do NOT ask all questions at once. Ask 2-3 at a time, wait for my answers, then continue.
- Research first, ask second — use every source available before asking me to fill gaps manually.
- Offer pre-filled options (A / B / C) where the answer is likely one of a few common patterns.
- Flag every field where you're inferring (vs. confirmed) so I can correct it.

STEP 1 — Ask for docs and URL upfront:

Ask me these two things before doing anything else:

1. "What's your company's website URL?"
2. "Do you have any technical docs you can paste or upload? (e.g. architecture diagrams, RFC or ADR docs, technical roadmap, system design docs, README, runbook, or even a relevant pull request description) — share whatever you're comfortable with. The more context you give me, the fewer questions I'll need to ask."

Wait for my response before continuing.

STEP 2 — Deep research (if URL provided):

If I gave a URL, research the company thoroughly before asking any questions. Look at:
- The main website (product pages, pricing, about, changelog, API docs if public)
- LinkedIn (company size, recent engineering hires, job postings — these reveal stack and priorities)
- GitHub (public repos reveal languages, frameworks, activity, and engineering culture)
- Crunchbase or PitchBook (funding stage, investors, growth signals)
- Engineering blog if one exists (reveals architectural decisions, tech stack, scaling challenges)
- Any public job descriptions (reveal required stack, team structure, current bets)

After researching, present a structured summary:
"Here's what I found about [Company]. Confirm or correct anything before I continue:
- Product and domain: ...
- Company stage & size: ...
- Tech stack signals: ...
- Engineering org signals: ...
- What I couldn't find and need to ask you about: ..."

STEP 3 — Extract from shared docs:

If I shared any technical documents, extract everything relevant before asking follow-up questions. Tell me what you extracted and what's still missing.

STEP 4 — Targeted follow-up questions only:

Only ask about gaps that research and docs couldn't fill. Cover:
- Primary tech stack (languages, frameworks, databases, infra, cloud provider)
- Repository and deployment model (monorepo/polyrepo, CI/CD pipeline, deployment frequency)
- Team structure (size, how it's organized, who owns what)
- Current technical priorities this quarter (new features, perf, reliability, paying down debt)
- Key production constraints (latency requirements, data sensitivity, compliance, scale)
- External dependencies and integrations (third-party APIs, data sources, partner systems)
- Anything about the codebase that would surprise someone new (legacy areas, known landmines, design choices that look weird but exist for a reason)

STEP 5 — Generate the filled template:

Once you have enough, generate the full template below. Do not leave blank fields.

---
TEMPLATE TO FILL:

# Project Context — [Project Name]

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

## Technical Stack
- Languages:
- Frameworks:
- Databases:
- Infrastructure / hosting:
- CI/CD:
- Key third-party integrations:

## Repository & Deployment
- Repo structure (monorepo / polyrepo):
- Deployment model and frequency:
- Environments (dev / staging / prod setup):

## Team
- My role:
- Team size and composition:
- Code review process:
- On-call / incident ownership:

## Current Focus
- This quarter's top technical priority:
- Known technical debt areas:
- Biggest current challenge or blocker:

## Constraints & Context
- Performance requirements:
- Data sensitivity / compliance (GDPR, SOC 2, HIPAA, etc.):
- Known landmines or "don't touch" areas:
- Architectural decisions that look weird but have a reason:

## Open Questions
- Technical decisions I haven't made yet that AI should help me think through:
---

Begin with Step 1 — ask for the URL and any docs.
```

---

## What to do with the output

1. Review the generated file — verify any inferred fields, especially around stack and constraints
2. The "Known landmines" and "Architectural decisions that look weird" fields are gold — be honest here
3. Save as `project-context.md` in the same folder as your `global-context.md`
4. See [examples/project-context-saas.md](../../examples/project-context-saas.md) for a reference (note: it's PM-oriented, but the format applies)

**If you're using Claude Code, wire it in now:**
```bash
# Run this from inside your project directory
cp ~/ai-context/project-context.md ./CLAUDE.md
```
Then verify it worked — open Claude Code inside your project and ask: *"What's my tech stack and what are the current technical priorities?"*

## Tips
- One context file per codebase/service — if you work across multiple repos, run this once per major one.
- The constraints section prevents AI from suggesting solutions that can't work in your environment (e.g., "just add Redis" when you're on a managed DB with no sidecar support).
- Update whenever you make a significant architectural change or start a new quarter with different priorities.

## Next step
[Step 3 — Build Your Company Context Files (Optional) →](./step-3-company-files.md)
