---
name: edge-synthesis
description: "The capstone of the market research stage. Run this once market evidence has been gathered and the user wants the verdict — 'do we have an edge', 'what is our wedge', 'should we build this given the competition', 'go or no-go on this market', 'how do we win', 'compare us to the field'. It compares the founder's idea, features, and strengths against the gathered market evidence, finds the defensible wedge (or proves there is none), and returns a go / kill / reposition verdict with the single most-decisive unknown. Reads the Market evidence section of PROJECT-CONTEXT.md; writes the Market verdict and appends to the verdict log. Hands genuinely uncertain, high-stakes calls to llm-council."
---

# Edge Synthesis

The capstone. The three gather skills produced the field, the rivals' gaps, and the winners' strengths; this one turns them into a decision about **the founder's** product: is there a defensible wedge, and is this a go?

## Before you start
1. Read `${CLAUDE_PLUGIN_ROOT}/rules/operating-principles.md`, `${CLAUDE_PLUGIN_ROOT}/rules/evidence-standards.md` (§ "Market evidence"), and `${CLAUDE_PLUGIN_ROOT}/rules/market-research-method.md`.
2. Read `${CLAUDE_PROJECT_DIR}/PROJECT-CONTEXT.md` — the whole `## Market evidence` section (Market map, Competitor teardowns, Strength recon) AND the founder's built features / strengths. If Market evidence is thin or missing, run the gather skills first; do not synthesize from a single probe.

## Procedure
1. **Compare, do not cheerlead.** Line the founder's idea / features / strengths up against the field. For each claimed strength, ask: is it a real differentiator, table stakes, or something a competitor already does better? Per operating principle #3, aim at disconfirmation — actively look for why the edge is not one.
2. **Find the wedge.** Cross the rivals' shared weaknesses (from `competitor-teardown`) with what the founder can credibly own. A wedge must be something competitors lack AND the founder can actually deliver — reject generic "better UX / cheaper."
3. **Name the decisive unknown.** The single piece of evidence that would most change the verdict — often conversion or willingness-to-pay, not pain.
4. **Escalate if genuinely split.** If the call is high-stakes and the evidence points both ways, hand it to `llm-council` rather than forcing a verdict.

## Output → PROJECT-CONTEXT.md, `## Market evidence` › Market verdict
- **The wedge** — defensible angle(s), each tied to specific evidence; or "no defensible wedge found," stated plainly.
- **Verdict** — GO (real edge; name it) / KILL (table stakes, or late into a won market) / REPOSITION (the evidence points to a different job or angle).
- **The decisive unknown** — what to test next, the one that matters most.

Append one line to the verdict log: date, "market", verdict, decisive unknown. Never "it depends" — say which parts hold, which do not, and the one piece of evidence that would resolve it.
