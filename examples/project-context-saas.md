# Project Context — Helio (Workforce Analytics Platform)

## Company
- Name: Helio
- Stage: Series B (~$28M raised)
- Industry: HR tech / workforce analytics
- Business model: B2B SaaS, annual contracts
- Company size: ~140 employees

## Product
- Product name: Helio Insights
- Category: Workforce analytics and headcount planning
- Core value proposition: Gives HR leaders real-time visibility into workforce health — attrition risk, span of control, and headcount gaps — without needing a data team.
- Current phase: Scaling — product-market fit confirmed, now focused on retention and expansion.

## Users
- Primary persona: VP of People or Chief People Officer at a 500–5,000 employee company. Non-technical. Owns workforce planning and board-level headcount reporting.
- Secondary persona: HR Business Partner (HRBP) who runs the day-to-day analysis and feeds insights to the VP.
- Key job-to-be-done: Surface attrition risk before it becomes a resignation, and build credible headcount plans for finance.
- Typical user frustration today: Pulling data from 3 systems (HRIS, ATS, payroll) into spreadsheets every month. By the time the report is ready, the data is stale.

## Team
- My role: PM for the Analytics core — I own the insights dashboard, alerting, and the headcount planning module.
- Team size: 4 engineers, 1 designer, 1 data analyst embedded on my squad.
- Key stakeholders: Head of Product (my manager), CTO (architecture sign-off), VP of Customer Success (surface area of complaints), 2 enterprise sales reps (ICP feedback).
- Decision-making process: I write the decision doc, align with CTO on technical approach, bring to Head of Product for prioritization trade-offs.

## Current Focus
- This quarter's top priority: Ship the headcount planning module (v1) — currently in beta with 3 customers.
- Key metric I own: 90-day feature adoption rate (target: 40% of active seats using Insights weekly).
- Biggest current challenge: The planning module requires a bi-directional HRIS sync we haven't built yet. Engineering estimate is 6 weeks. Sales needs it in 4.

## Strategic Context
- Main bets: (1) Expand from reporting into planning (our differentiator vs legacy vendors). (2) Win the mid-market (500–2,000 employees) before enterprise players catch up.
- Known constraints: We have 2 engineers who understand the data pipeline — bus factor risk. GDPR compliance limits what we can store for EU customers.
- What "winning" looks like in 12 months: 85% gross retention, NRR >115%, headcount planning module as standard in all new contracts.

## Open Questions
- Should the headcount planning module be a separate SKU or included in base? Sales is split.
- How do we handle customers who won't give us HRIS write access? Do we support a CSV export fallback?
