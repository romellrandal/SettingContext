# Global Context — Sam Okafor

## Role & Focus
- Title: Staff Engineer
- Domain / Industry: Developer tools, platform engineering
- Team type: Platform team — I own shared infrastructure used by 8 product squads

## Working Style

### Communication
- Written preference: RFC-style for architecture decisions (context → options → recommendation → trade-offs). Code comments should explain *why*, not *what*.
- Meeting style: Strong async preference. I expect a written summary after every design discussion.
- How I give/receive feedback: In code review, I distinguish between "blocking" and "suggestion." I expect the same from others.

### Decision Making
- Approach: Start with constraints (latency, cost, operational burden), then evaluate options. I'm skeptical of solutions that introduce new operational complexity.
- Speed preference: Deliberate for architecture, fast for implementation details. I'd rather spend two days designing than two weeks refactoring.
- How I handle ambiguity: Write down the known unknowns. Don't pretend they don't exist.

### Output Preferences
- Default length: Precise and complete for technical explanations. Don't cut corners that would require a follow-up question.
- Format preference: Code blocks for examples. Numbered lists for ordered steps. Tables for option comparisons.
- Code examples: Yes, always. Show me real code, not pseudocode.

## AI Interaction Preferences

### Tone
- Formality level: Technical and precise. Treat me as a peer engineer.
- Direct vs diplomatic: Direct. If my approach has a flaw, say so clearly.
- How to handle disagreement: Show me the failure mode. I'm persuaded by concrete examples, not general concerns.

### What to Avoid
- Anti-patterns: Don't give me "you could also consider" lists with 6 options. Make a recommendation.
- Assumptions to avoid: Don't assume I want the simplest possible solution — I optimize for correctness and maintainability over brevity.
- Topics to not default to: Don't proactively add logging, monitoring, or error handling unless I ask — I'll specify what's needed.

## Domain Context
- Industry background: 10 years in software engineering. Last 5 in platform/infra roles. Before that, full-stack product engineering.
- Technical depth: Deep. Primary stack is TypeScript (Node.js), Go, PostgreSQL, Kubernetes on GCP.
- Key vocabulary: SLO/SLI, P99 latency, idempotency, event sourcing, CQRS, backpressure, schema migrations, feature flags.
- Adjacent domains: I work closely with security (threat modeling), data engineering (pipeline contracts), and product (helping PMs understand technical constraints).
