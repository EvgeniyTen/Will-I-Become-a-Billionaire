# Launch Gate

**Stage goal:** turn early traction into a repeatable, sustainable growth engine while hardening the product and building an actual company around it. The MVP proved the product deserves to exist; Launch proves the business deserves to grow.

**Exit condition (all three):**
1. Growth is repeatable and channel-driven, with defensible unit economics.
2. The product handles production workloads.
3. Operations run without founder bottlenecks.

## Necessity check — are you hardening the right thing, and not expanding too soon?
Launch is where companies with real traction still fall apart if the organization around the product cannot keep up. Before chasing a new market or a funding-driven expansion, confirm the original market's growth is actually repeatable. New markets are where product-market fit goes to die.

## Exit criteria in detail
- **Repeatable, channel-driven growth.** You acquire users predictably through specific channels with understood economics: CAC, LTV, and payback period are numbers you know and can defend. A pipeline that only moves when the founder pushes does not qualify.
- **Production-ready and hardened.** Infrastructure is hardened; security and compliance are in order; reliability holds under real production conditions, not just the ones you tested for.
- **Operations without founder bottlenecks.** Processes and automation exist; the founder is no longer personally handling support, triage, sprint planning, or reporting.

## Failure modes to detect
- **Technical debt comes due.** MVP shortcuts that ran fine now meet production traffic, new features, and complexity, and start accruing interest. Detection: rising incident rate, fragile areas, thin test coverage that re-breaks on each feature. Remedy: architectural audit, targeted refactor, meaningful test-coverage expansion.
- **The founder becomes the bottleneck.** The instinct that was an asset at MVP is now the constraint. Detection: hour-long decisions take a week to reach; support piles up because only the founder knows the answer; tasks happen only when the founder remembers. Remedy: full audit of what the founder personally handles → systematize / delegate / keep.
- **Security and compliance no longer deferrable.** Theoretical risks become real exposure with real users and data; SOC 2 / GDPR / HIPAA requirements now apply. Detection: real data in production without a current security/compliance review. Remedy: treat findings as required remediations before the next wave of users, not suggestions.
- **Expansion before ready.** Entering a market meaningfully different from the original introduces new behaviors, compliance, payment infra, and expectations the product was not designed around — and you lose the ability to read your own data. Detection: expansion planning while original-market growth is still founder-driven or un-repeatable.

## Sober questions to ask the founder
- "What are your CAC, LTV, and payback, and which channel reliably produces customers without you?"
- "What breaks first under 10x production traffic, and is there test coverage protecting it?"
- "List everything that only happens because you personally remember to do it."
- "Has a security/compliance review been run against the frameworks your buyers require?"
- "Is original-market growth repeatable yet — or are you expanding to escape a plateau?"

## Verdict guidance
PASS requires all three exit conditions on real evidence. Channel-driven growth with unknown unit economics is NOT YET. A product that has not been hardened or reviewed for security/compliance is NOT YET regardless of growth. Expansion ambitions on top of un-repeatable original growth are a RECONSIDER signal.
