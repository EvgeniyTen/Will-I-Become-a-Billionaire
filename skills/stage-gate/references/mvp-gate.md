# MVP Gate

**Stage goal:** translate a validated problem into a working product that real users actually use — the smallest, most focused iteration that generates real evidence of product-market fit. Secondary goal: move fast WITHOUT accruing compounding technical debt, and invest in persistent context from day one.

**Exit condition:** genuine product-market fit evidence — a specific, identifiable group finds the product valuable enough to return to it (retention), pay for it (revenue), or tell others (referral), as a pattern across cycles.

## Necessity check — are you building the right thing, and only that?
The MVP is still an evidence-gathering exercise, now about the solution. Before each feature: is it inside the written scope, or is it founder enthusiasm dressed as product thinking? The decision point is "have real users told us they cannot get value without this?" — not "would this be nice?"

## Exit criteria
- **Genuine PMF evidence, not early-traction noise.** Retention/revenue/referral that holds across multiple iteration cycles. Apply the evidence standards:
  - Sean Ellis test: >40% of active users would be "very disappointed" to lose it.
  - Effort test: the product is starting to pull (retaining on its own) rather than being pushed (founder heroics).
- **No false-positive masquerade.** You have explicitly ruled out signups without activation, revenue without retention, and spike-without-staying.

## Failure modes to detect
- **Agentic technical debt.** Without specs and a readable CLAUDE.md, each AI session re-derives foundational decisions and they drift; the codebase has no coherent mental model. This compounds and surfaces late. Detection: no architecture doc, no CLAUDE.md, "the model just figures it out each time."
- **False product-market fit.** Impressive early numbers from ephemeral sources (friends, investor portfolio, a headline) read as PMF. Detection: strong launch-week metrics, no retention pattern at week 6/12.
- **Zero-friction scope creep.** Each addition is individually defensible and cheap, so the product sprawls past its boundary and loses direction. Detection: features being added that are not in a written scope, justified by "it only took an afternoon."
- **Insecure by inexperience.** AI generates code that works, not code that is secure; vulnerabilities are invisible until exploited. Detection: live or imminent MVP handling real user data with no security review.

## Required disciplines (check they exist)
- **Architecture defined before building** — a CLAUDE.md / architectural context document the AI reads each session.
- **Scope defined and enforced** — what it does, what it deliberately does not, and the evidence that would justify additions.
- **Security review before any user** — auth/session handling, data exposure in API responses, input validation/injection, vulnerable dependencies.
- **Measurement framework before launch** — retention benchmarks, activation criteria, Day-7 and Day-30 targets, and a written definition of what a false positive looks like.

## Sober questions to ask the founder
- "What would a skeptic say about these traction numbers? Make that case."
- "Where is your scope written down, and what is the last feature you said no to?"
- "If you disappeared for two weeks, would retention hold — or does it depend on your personal effort?"
- "Has any code touching auth, secrets, or user data been reviewed before users arrived?"

## Pivot logic
If three or more iteration cycles pass with no movement toward PMF benchmarks, run a diagnostic before deciding: Is a segment in the data responding differently? Is the gap a positioning problem or a product problem? What would have to be true for the current product to find PMF, and is that realistic? Let the answers decide: adjust, pivot, or return to the Idea stage. Failing to confirm the direction is the stage working as designed.
