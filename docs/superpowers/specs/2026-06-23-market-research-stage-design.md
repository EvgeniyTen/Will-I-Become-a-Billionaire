# Design: Outside-In Market Research Stage

- **Date:** 2026-06-23
- **Status:** Approved (design); pending implementation plan
- **Scope:** Add a market/competitor research capability to the `will-i-become-a-billionaire` plugin as four sibling skills plus shared standards.

## 1. Problem

The plugin currently gathers evidence **inside-out only**: `project-intake` surveys the founder and reads the founder's own repositories, and the gates judge what is built-vs-proven from that. There is no capability that gathers **outside-in** evidence — the market, the competitors, willingness-to-pay, and how proven players retain users.

In practice this gap forces the gates to judge necessity and product-market-fit without ever looking at whether a paid market exists, whether the wedge is already occupied, or what the field's strengths are. The evidence-gathering methodology that fills this gap has now been exercised end-to-end (competitor pricing/WTP sweep, direct-competitor teardown, retention teardown, and a defensible-edge synthesis with a go/kill verdict). This spec codifies that methodology as reusable plugin capability.

## 2. Goals / Non-goals

**Goals**
- Add an outside-in market-evidence stage that mirrors `project-intake`'s inside-out role.
- Produce durable market evidence into `PROJECT-CONTEXT.md` that the existing gates consume.
- Encode the discipline that made the methodology trustworthy: adversarial verification of every recorded claim, a WTP evidence hierarchy, and an explicit go/kill verdict.
- Stay portable: no hard dependency on the Workflow harness.

**Non-goals (YAGNI)**
- No automated competitor-discovery crawlers or paid market-data API integrations.
- No fake-door / landing-page builder (separate, later work).
- No rigid structured-output schemas for research agents (see §7 — direct lesson).
- No changes to hooks or the five council agents.

## 3. Architecture & flow placement

The four new skills form an **outside-in branch** that runs alongside `project-intake` and feeds the existing diagnosis/gate engine:

```
project-intake (inside-out: founder's code) ─┐
                                              ├─→ stage-diagnosis → stage-gate → llm-council
[ market-scan → (competitor-teardown ∥ strength-recon) → edge-synthesis ]  ─┘
        (outside-in: the market)
```

Within the stage the order is a pipeline:
1. `market-scan` runs first — cheapest, can kill early if there is no paid market.
2. `competitor-teardown` and `strength-recon` run next (independent; parallel where possible), seeded by the player list `market-scan` produced.
3. `edge-synthesis` is the capstone — it compares the founder's idea/features/strengths against everything gathered and emits the verdict.

## 4. The four skills

Each skill is one `skills/<name>/SKILL.md` with verbose, trigger-rich `description` frontmatter matching the existing plugin style (model-invoked and callable via `/name`). Each reads `rules/operating-principles.md`, `rules/evidence-standards.md`, and the new `rules/market-research-method.md` on start, and reads/writes the `## Market evidence` section of `PROJECT-CONTEXT.md`.

### 4.1 `market-scan`
- **Job:** Is there a real, *paid* market, and who is in it? Outside-in sweep of direct + adjacent products; is there willingness-to-pay; is there unmet demand vs free substitutes.
- **Input:** `PROJECT-CONTEXT.md` (what the thing is). If absent, ask the user for a one-line description of the product and target user.
- **Procedure:** fan out research angles (direct competitors, adjacent paid precedent, demand signals, free-substitute counter-signal); adversarially verify each claim; classify WTP evidence by strength per the evidence standard.
- **Output → `Market map`:** direct + adjacent players, WTP band, demand-vs-free-substitute read, and an explicit **shortlist of competitors to tear down next**.

### 4.2 `competitor-teardown`
- **Job:** Deep dive on the 1–3 closest competitors → free/paid split, traction (or absence), reviews/churn, positioning, and the **gaps / shared weaknesses that are the founder's openings**.
- **Input:** the shortlist from `market-scan` (or competitors the user names directly).
- **Procedure:** one research agent per competitor (pricing and what the paywall gates, headline positioning, real reviews across App Store / Reddit / Product Hunt / etc., churn reasons, requested-but-missing features), then a gaps synthesis across them. Distinguish real sentiment from self-seeded marketing.
- **Output → `Competitor teardowns`:** per-competitor teardown + shared weaknesses framed as openings.

### 4.3 `strength-recon`
- **Job:** How do the **proven** players stay strong — retention/habit-loop and moat — and what transfers to the founder's product? (the "strengths" study)
- **Input:** proven adjacent players surfaced by `market-scan`.
- **Procedure:** retention-mechanics research (habit loop trigger→action→reward, resurfacing, churn reasons, time-to-first-value) + moat analysis + an explicit transferable-vs-content-dependent split.
- **Output → `Strength recon`:** retention/moat playbook + what transfers vs what is content-specific.

### 4.4 `edge-synthesis`
- **Job:** Compare the founder's idea/features/strengths against all gathered evidence → the defensible wedge(s) + a **go / kill / reposition** verdict.
- **Input:** the full `## Market evidence` section + the founder's features/strengths from `PROJECT-CONTEXT.md`.
- **Procedure:** aim at disconfirmation (operating principle #3) — find where the founder is genuinely differentiated vs where they are table-stakes or a late entrant; name the single most-decisive remaining unknown. Hand genuinely uncertain, high-stakes calls to `llm-council`.
- **Output → `Market verdict`:** defensible wedge(s) + verdict, written to `PROJECT-CONTEXT.md`, plus a one-line entry appended to the existing verdict log (date, "market", verdict, decisive unknown).

## 5. Shared research method — `rules/market-research-method.md` (new)

A shared reference all four skills read, so the engine is defined once:
- **Fan-out → parallel research subagents → adversarial verification** (≥2 of 3 reviewers "refuted" kills a claim) → only survivors are recorded.
- **Free-text reports, not rigid schemas** — the synthesis is done by the calling skill (see §7).
- **go/kill discipline** with thresholds fixed *before* the run.
- **Portability:** spawn subagents like `llm-council`; the Workflow harness is an *optional accelerator* when available, never a requirement.

## 6. Evidence standards extension — `rules/evidence-standards.md` (edit)

Add a `## Market evidence: signal vs noise` section:
- **WTP evidence hierarchy:** a competitor charging money for X ≫ "I'd use it" on a landing page ≫ generic interest. Stated intent is not payment.
- **Pain ≠ WTP:** a validated complaint does not prove anyone will pay to fix it; name the substitute they use today.
- **Occupied-but-unwon wedge:** a competitor existing is demand evidence; a competitor with *traction* is a threat — separate the two.
- **Traction signals:** real third-party reviews/ratings vs self-seeded testimonials.
- **Discipline:** if a market claim has not been adversarially verified, it is not evidence.

## 7. Lessons encoded

- **No rigid `StructuredOutput` schemas for research agents.** During the exercise, strict all-required schemas caused agents to stuff full reports into one string and blow the retry cap, while free-text agents succeeded. The method mandates free-text reports synthesized by the calling skill.
- **Adversarial verification is mandatory**, not optional — it is what killed the plausible-but-false "people pay for resurfacing" claim.
- **Session-token awareness:** keep fan-out lean (a few focused agents), since large fan-outs hit session limits mid-run.

## 8. Surface / wiring changes

- 4 new `skills/<name>/SKILL.md` files (+ `references/` only if a skill needs a long rubric; otherwise the shared `rules/` file suffices).
- `rules/market-research-method.md` — new.
- `rules/evidence-standards.md` — edited (new section).
- `README.md` — update the architecture tree, the skills list, and the "How the pieces work together" paragraph to include the outside-in branch.
- `.claude-plugin/plugin.json` — bump `version` `0.2.0 → 0.3.0` (skills are auto-discovered from `skills/`; no explicit registration needed). Optionally add a keyword (e.g. `market-research`).
- `PROJECT-CONTEXT.md` schema — document the new `## Market evidence` section in `skills/project-intake/references/recon-checklist.md` (the file that defines the artifact schema), so intake-written artifacts reserve the section.

## 9. Risks & open points

- **Skill-trigger overlap:** four new descriptions must not steal triggers from `stage-gate` / `llm-council`. Each description states its narrow job and defers synthesis/verdict-on-internal-evidence to the gates.
- **Surface growth:** 5 → 9 skills. Accepted per the chosen decomposition; the shared `rules/` file keeps procedure duplication low.
- **`market-scan` with no named competitors:** must degrade gracefully to adjacent-product discovery from the product description rather than failing.

## 10. File-by-file change list (for the plan)

New:
- `skills/market-scan/SKILL.md`
- `skills/competitor-teardown/SKILL.md`
- `skills/strength-recon/SKILL.md`
- `skills/edge-synthesis/SKILL.md`
- `rules/market-research-method.md`

Edit:
- `rules/evidence-standards.md` (add §"Market evidence: signal vs noise")
- `README.md` (architecture + skills list + flow paragraph)
- `.claude-plugin/plugin.json` (version bump, optional keyword)
- `skills/project-intake/references/recon-checklist.md` (reserve `## Market evidence` in the artifact schema)
