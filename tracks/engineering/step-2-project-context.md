# Step 2 — Build Your Project Context File

## What this creates
A `project-context.md` file with the technical architecture, team structure, deployment environment, and engineering priorities for your project. This gets loaded in every AI session within a specific project so the AI already knows your stack and constraints.

## Time required
~10–15 minutes

## What you'll need
- Your company's website URL (optional — helps AI infer product domain)
- A rough sense of your current quarter's technical priorities

---

## The Prompt

Copy everything between the `---` lines below and paste it into your AI tool.

---

```
You are helping me build a project context file for my AI tools. This file gives the AI the technical and organizational context it needs to be genuinely useful on my project — stack, architecture, team, constraints, and current priorities.

Your job is to interview me and then generate a filled version of the template below.

IMPORTANT INSTRUCTIONS:
- Start by asking for my company's website URL. If I provide one and you can browse it, infer the product domain and company stage, then confirm before asking follow-ups.
- If I don't provide a URL, ask for a 2-3 sentence description of what the company builds and who it's for.
- Do NOT ask all questions at once. Ask 2-3 at a time, wait for my answers, then continue.
- After each batch of answers, summarize what you've learned and flag any gaps before moving on.
- Offer pre-filled options (A / B / C) where the answer is likely one of a few common patterns.

START by asking:

"What's the URL for your company or project? I'll use it to understand the product domain, then ask targeted follow-up questions about your technical environment."

After I respond, continue the interview covering:
- Primary tech stack (languages, frameworks, databases, infra, cloud provider)
- Repository and deployment model (monorepo/polyrepo, CI/CD pipeline, deployment frequency)
- Team structure (size, how it's organized, who owns what)
- Current technical priorities this quarter (new features, perf, reliability, paying down debt)
- Key production constraints (latency requirements, data sensitivity, compliance, scale)
- External dependencies and integrations (third-party APIs, data sources, partner systems)
- Anything about the codebase that would surprise someone new (legacy areas, known landmines, design choices that look weird but exist for a reason)

Once you've collected enough to fill the template below, generate it fully populated. Flag any fields where you're inferring rather than working from something I explicitly told you.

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

Begin by asking for the company or project URL.
```

---

## What to do with the output

1. Review the generated file — verify any inferred fields, especially around stack and constraints
2. The "Known landmines" and "Architectural decisions that look weird" fields are gold — be honest here
3. Save as `project-context.md` in the same folder as your `global-context.md`
4. See [examples/project-context-saas.md](../../examples/project-context-saas.md) for a reference (note: it's PM-oriented, but the format applies)

## Tips
- One context file per codebase/service — if you work across multiple repos, run this once per major one.
- The constraints section prevents AI from suggesting solutions that can't work in your environment (e.g., "just add Redis" when you're on a managed DB with no sidecar support).
- Update whenever you make a significant architectural change or start a new quarter with different priorities.

## Next step
[Step 3 — Build Your Company Context Files (Optional) →](./step-3-company-files.md)
