---
name: stage-diagnosis
description: "Determine which startup stage a project is ACTUALLY in (Idea, MVP, Launch, or Scale) and catch stage inflation before any other work proceeds. Use this skill whenever the user is starting, evaluating, or describing a project, is about to build something, claims to be at a particular stage, or asks any of: should I build this, are we ready to launch, do we have product-market fit, is my MVP done, should we raise, should we scale, should we expand. ALWAYS run this before stage-gate or before generating production code, because every downstream judgment is wrong if the stage is misidentified. Founders systematically believe they are further along than the evidence supports; this skill exists to correct that."
---

# Stage Diagnosis

The judgment that routes the whole framework: establish the project's TRUE current stage, separating where the founder *thinks* they are from where the *evidence* puts them.

## Why this matters
The three most consequential AI-era failures — mistaking building for validating, premature scaling, and false product-market fit — are all the same error in different clothes: *believing you are further along than you are*. A gate review against the wrong stage gives confident, useless answers. So diagnosis comes first, every time.

## Procedure

1. **Read the project's memory, if it exists.** If `${CLAUDE_PROJECT_DIR}/PROJECT-CONTEXT.md` is present, read it first — it holds what is BUILT (from code recon) and what is PROVEN (from the intake survey). The gap between those two is the primary stage-inflation signal. If it does NOT exist and the user clearly has a real project or product, suggest running the `project-intake` skill first so the diagnosis is grounded in reality rather than self-description.

2. **Read the standards.** Read `${CLAUDE_PLUGIN_ROOT}/rules/operating-principles.md` and `${CLAUDE_PLUGIN_ROOT}/rules/evidence-standards.md`.

3. **Capture the founder's claimed stage.** What stage do they think they are in, explicitly or implicitly?

4. **Score against the real signals.** Read `${CLAUDE_PLUGIN_ROOT}/skills/stage-diagnosis/references/stage-signals.md` and work through the entry and exit signals for each stage. Look specifically for the inflation traps listed there. Use PROJECT-CONTEXT.md: a product built to Launch grade with only MVP-grade evidence is still at MVP.

5. **State the verdict plainly.** Output three things and nothing softer:
   - **Claimed stage** vs **evidence-supported stage.**
   - If they differ, the specific gap — the evidence that is *missing* to justify the claimed stage (e.g., "You have a polished, shipped app but no retention pattern, so you are still in MVP, not Launch").
   - **The gate to run next** — name the stage whose gate applies (`stage-gate` skill, reading the matching gate file).

6. **Do not flatter.** If the honest read is that they are a stage behind where they think, say so directly and explain why with reference to the evidence standard, not opinion. Being one stage behind is the normal case, not an insult.

## Handoff
After diagnosis, the natural next step is the `stage-gate` skill for the evidence-supported stage. If a specific build/launch/scale decision inside the diagnosis is genuinely uncertain and high-stakes, the `llm-council` skill can pressure-test it from five angles.
