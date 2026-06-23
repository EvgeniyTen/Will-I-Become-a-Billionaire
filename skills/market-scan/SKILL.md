---
name: market-scan
description: "Outside-in opener of the market research stage. Run this when the user wants to know whether a real, PAID market exists for an idea or product and who is already in it — 'is there a market for this', 'who are the competitors', 'is anyone paying for this', 'size up the space', 'is this idea already taken'. It sweeps direct AND adjacent products, weighs willingness-to-pay, and separates real unmet demand from free substitutes, then hands a shortlist of competitors to competitor-teardown. The outside-in counterpart to project-intake. Reads PROJECT-CONTEXT.md; writes a Market map into its Market evidence section. Pair with competitor-teardown, strength-recon, and edge-synthesis."
---

# Market Scan

The opening probe of the outside-in stage. It answers two questions: **is there a real, paid market here, and who is in it?** It does not pick a winner — it maps the field and hands the closest players to `competitor-teardown`.

## Before you start
1. Read `${CLAUDE_PLUGIN_ROOT}/rules/operating-principles.md`, `${CLAUDE_PLUGIN_ROOT}/rules/evidence-standards.md` (esp. § "Market evidence"), and `${CLAUDE_PLUGIN_ROOT}/rules/market-research-method.md`.
2. Read `${CLAUDE_PROJECT_DIR}/PROJECT-CONTEXT.md` for what the product is and who it is for. If it is absent, ask the user for one line — what it does and who for. Do not run a scan against a vague target.

## Procedure
Run the method's loop (decompose → fan out → verify → synthesize) over these angles:
- **Direct competitors** — products doing the same job for the same user.
- **Adjacent paid precedent** — products in neighbouring spaces whose users already PAY for a related job. This is where willingness-to-pay is proven even when the direct space is young.
- **Demand signal** — are real people asking for this (forums, communities, reviews), in their own words and about past behaviour, not hypothetical "would you use it" interest.
- **Free-substitute counter-signal** — what people use INSTEAD, for free, today (a folder, a spreadsheet, a habit). The honest competitor is usually "nothing / a free workaround," and it sets the bar to beat.

Verify every load-bearing claim adversarially before recording it. Apply the WTP hierarchy and the pain ≠ WTP test from the evidence standard.

## Output → PROJECT-CONTEXT.md, `## Market evidence` › Market map
- The field: direct + adjacent players (name, what they charge, for what).
- WTP read: is there a defensible price band, and where does it come from (direct vs adjacent precedent)?
- Demand vs free substitute: is the pain real, and what does the user do about it today?
- **Shortlist (1–3) of competitors for `competitor-teardown`**, and which proven players `strength-recon` should study.

Keep it factual and sourced. If the honest read is "no paid market / the free substitute wins," say so plainly — that is a kill signal `edge-synthesis` must hear, not a wall to push past.
