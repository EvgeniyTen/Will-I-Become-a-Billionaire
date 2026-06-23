---
name: competitor-teardown
description: "Deep teardown of the 1-3 closest competitors in the market research stage. Run this when the user wants to understand specific rivals in detail — 'tear down this competitor', 'how does X make money', 'what are they missing', 'analyse the competition', 'where are the gaps', 'why would anyone pick us over them'. For each competitor it maps pricing and what the paywall gates, real traction vs self-seeded hype, reviews and churn, and the shared weaknesses that are the founder's openings. Seeded by market-scan's shortlist, or competitors the user names. Reads PROJECT-CONTEXT.md; writes Competitor teardowns into its Market evidence section. Pair with market-scan, strength-recon, and edge-synthesis."
---

# Competitor Teardown

Goes deep where `market-scan` went wide. For the closest 1–3 competitors it finds how they actually work and — the point — **where they are weak in the same way, because shared weakness is the founder's opening.**

## Before you start
1. Read `${CLAUDE_PLUGIN_ROOT}/rules/operating-principles.md`, `${CLAUDE_PLUGIN_ROOT}/rules/evidence-standards.md` (§ "Market evidence"), and `${CLAUDE_PLUGIN_ROOT}/rules/market-research-method.md`.
2. Get the target list: the shortlist in `PROJECT-CONTEXT.md` › Market map, or competitors the user names. If neither exists, run `market-scan` first.

## Procedure
One research subagent per competitor (in parallel), each returning a free-text teardown covering:
- **Pricing & paywall** — free vs paid tiers, and exactly what the paywall gates (a feature? volume? sync?). Where the free tier already does the core job, the moat is thin.
- **Traction, honestly** — real third-party reviews / ratings / community vs self-published testimonials. A brand-new product with a seeded "5.0 (6 reviews)" has demand-by-existence but no proven traction; say which it is.
- **Reviews & churn** — what real users praise, complain about, and cancel over.
- **Requested-but-missing** — features users ask for that the product lacks.

Then synthesize across them yourself: the **weaknesses they share** (the structural openings) and any gap only one of them has. Verify load-bearing claims adversarially; treat marketing copy as a claim to check, not a fact.

## Output → PROJECT-CONTEXT.md, `## Market evidence` › Competitor teardowns
- Per-competitor: pricing/gate, traction read, top complaints, churn reasons.
- **Shared weaknesses framed as openings** — the handoff `edge-synthesis` turns into a wedge.

Keep each claim sourced. Distinguish "occupied" (a competitor exists) from "won" (a competitor has traction) — see the evidence standard.
