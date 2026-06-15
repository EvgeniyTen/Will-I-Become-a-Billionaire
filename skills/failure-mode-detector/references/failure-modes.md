# Failure-Mode Catalog

The AI-era startup failure modes, across all stages. Each entry: what it is, the detection signal to watch for, and the antidote. AI makes every one of these easier to fall into and harder to see, because it removes the cost and delay that used to act as a warning.

## Idea-stage failures

### Mistaking building for validating
What: a runnable prototype is treated as proof the problem is real and the hypothesis was right.
Signal: the user offers a demo, a build, or generated metrics as their validation; no real user conversations behind the conviction.
Antidote: the prototype is a prop for conversations, not evidence. The conversations are the evidence. Put it in front of real target users and listen.

### Premature scaling
What: execution races ahead of validated problem-solution fit; you commit to a path before proving it is worth committing to.
Signal: significant codebase or feature work with no real user evidence; "let's just build it and see."
Antidote: keep sense-making ahead of building. Stop expanding until problem-solution fit is real.

### Loss of objectivity (confirmation bias with a research engine)
What: AI is used to confirm a held belief — it will always find support and a fundable market number.
Signal: rich supporting evidence, thin or absent disconfirming search; TAM tuned to look fundable.
Antidote: aim the same tool at refutation. Ask it to argue against the idea, find failed competitors, and surface what a supportive synthesis would bury.

## MVP-stage failures

### Agentic technical debt
What: without specs and a readable CLAUDE.md, each AI session re-derives foundational decisions; they drift; the codebase loses any coherent mental model. Unlike ordinary debt, this compounds.
Signal: no architecture doc, no CLAUDE.md, "the model figures it out each session," structure no one can fully explain.
Antidote: define and document architecture before building; maintain a CLAUDE.md the model reads every session; log decisions as they are made.

### False product-market fit
What: impressive early numbers from ephemeral sources read as PMF.
Signal: strong launch-week metrics, no retention pattern at week 6/12; energy came from friends, an investor's network, or a headline.
Antidote: demand a retention pattern across cycles; apply the Sean Ellis and effort tests; make the skeptic's case against the numbers.

### Zero-friction scope creep
What: each addition is individually defensible and cheap, so the product sprawls past its boundary and loses direction.
Signal: features added that are not in a written scope, justified by low effort ("only an afternoon").
Antidote: a written scope defining what the product does, does not do, and the user evidence that would justify additions. Decision becomes "have users told us they cannot get value without this?"

### Insecure by inexperience
What: AI generates code that works, not code that is secure; vulnerabilities stay invisible until exploited.
Signal: a live or imminent MVP handling real user data with no security review.
Antidote: a security review before any user — auth/session handling, data exposure in API responses, input validation/injection, vulnerable dependencies. Human review for anything touching auth, secrets, or data.

## Launch-stage failures

### Technical debt comes due
What: MVP shortcuts meet production traffic and complexity and start accruing interest.
Signal: rising incidents, fragile areas, thin test coverage that re-breaks each feature.
Antidote: architectural audit, targeted refactor of the worst, meaningful test-coverage expansion; document the decisions that lived in your head into CLAUDE.md.

### The founder becomes the bottleneck
What: the in-every-loop instinct that was an asset at MVP is now the constraint.
Signal: hour-long decisions take a week; support piles up because only the founder knows the answer; tasks happen only when the founder remembers.
Antidote: audit everything the founder personally handles → systematize / delegate to non-founder / keep. Build the systems that replace founder attention.

### Security and compliance deferred
What: theoretical risks become real exposure; SOC 2 / GDPR / HIPAA now apply.
Signal: real data in production without a current review; enterprise deals stalling on missing controls.
Antidote: a systematic security/compliance review before production scale; treat findings as required remediations, not suggestions.

### Expansion before ready
What: entering a meaningfully different market introduces new behaviors, compliance, payment infra, and expectations the product was not designed around.
Signal: expansion planning while original-market growth is still founder-driven or not repeatable.
Antidote: confirm original-market growth is repeatable and channel-driven first; do not trade data clarity for an unproven audience.

## Scale-stage failures

### Mis-delegating the operational layer
What: handing systems off too fast loses founder-only context; holding too long makes the founder the bottleneck.
Signal: institutional knowledge lives only in the founder's head and undocumented workflows.
Antidote: codify it into documented, auditable, transferable systems; mature them until trustworthy, then actually trust them.

### Building a GTM function too late
What: organic and founder-led growth hits its ceiling and nothing replaces it.
Signal: flattening user curves, rising CAC, pipeline that only moves with the founder.
Antidote: a real (not necessarily large) GTM engine — segmentation, messaging, sales/analyst motions, brand story — before the ceiling stalls growth.

## Cross-cutting reminder
If you are unsure whether something is a failure mode, the asymmetry rule applies: the cost of over-estimating your progress (premature scaling, false PMF, wasted build) is far higher than the cost of pausing to check. When in doubt, flag and verify.
