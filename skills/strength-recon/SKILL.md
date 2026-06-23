---
name: strength-recon
description: "Studies how the PROVEN players in the space stay strong — the strengths half of the market research stage. Run this when the user wants to learn from incumbents that clearly work — 'how does X retain users', 'what makes them sticky', 'what is their moat', 'why do people keep paying', 'what should we copy', 'study the winners'. It reverse-engineers retention and habit-loop mechanics and defensibility from products with real traction, then separates what transfers to the founder's product from what is specific to their content type. Seeded by market-scan's proven-player list. Reads PROJECT-CONTEXT.md; writes Strength recon into its Market evidence section. Pair with market-scan, competitor-teardown, and edge-synthesis."
---

# Strength Recon

`competitor-teardown` finds where rivals are weak; this finds where the proven players are **strong**, so the founder learns the retention and moat mechanics instead of reinventing them. Study products with real traction — not betas.

## Before you start
1. Read `${CLAUDE_PLUGIN_ROOT}/rules/operating-principles.md`, `${CLAUDE_PLUGIN_ROOT}/rules/evidence-standards.md` (§ "Market evidence"), and `${CLAUDE_PLUGIN_ROOT}/rules/market-research-method.md`.
2. Targets: the proven adjacent players named by `market-scan`, or by the user. If nothing in the space is established, say so — there may be no strength to study yet, which is itself a finding.

## Procedure
One research subagent per proven player (in parallel), each returning a free-text report on:
- **The retention mechanic** — the specific feature that creates a recurring reason to return (daily review, resurfacing / digest, streaks, push), and its cadence. Describe the habit loop: trigger → action → reward.
- **Why long-term users stay** — real testimony from people using it for months or years, and the reward they name.
- **Churn reasons** — why even fans cancel (price, lock-in, a core feature that breaks).
- **The moat** — what would keep users if a funded incumbent copied it tomorrow.

Then split the findings yourself: **what transfers** to the founder's product vs **what is content-/context-specific** and would not survive the move. Verify load-bearing claims adversarially.

## Output → PROJECT-CONTEXT.md, `## Market evidence` › Strength recon
- The retention / habit-loop and moat mechanics that work in this space.
- Transferable vs content-dependent split — the actionable part for `edge-synthesis`.

Sourced and concrete. Name the single mechanic most worth copying.
