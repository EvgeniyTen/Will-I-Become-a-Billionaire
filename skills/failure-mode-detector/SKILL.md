---
name: failure-mode-detector
description: "Catch AI-era startup anti-patterns WHILE the work is happening, not just at formal gate reviews. Use this skill proactively whenever the user is actively building, adding features, generating significant code, about to ship, expanding scope, interpreting early metrics, or celebrating early traction — even if they do not explicitly ask for a review. It scans the current work against a catalog of failure modes (mistaking building for validating, premature scaling, confirmation bias, agentic technical debt, false product-market fit, scope creep, insecure-by-inexperience, founder-as-bottleneck, expansion too early) and flags the specific one with its antidote. Its trigger is different from stage-gate: gates fire at transition points, this fires continuously during construction."
---

# Failure-Mode Detector

A continuous watch for the failure modes that AI makes easier and less visible. Where `stage-gate` evaluates at a decision point, this skill is for the middle of the work — the moment a feature is being added, code is being generated, or a number is being celebrated.

## Why this is separate
The defining AI-era risk is not that founders make new mistakes; it is that the old mistakes lost their natural friction. Building feels free, so scope creeps and execution races ahead of validation without anyone consciously deciding to. A checklist at the end of a stage is too late. This skill is the active sensor during the build.

## Procedure

1. **Load the catalog.** Read `${CLAUDE_PLUGIN_ROOT}/skills/failure-mode-detector/references/failure-modes.md`. (Read `${CLAUDE_PLUGIN_ROOT}/rules/operating-principles.md` too if it is not already in context.)

2. **Scan the current activity.** Look at what the user is actually doing or proposing right now and match it against the catalog's detection signals. Be especially alert when:
   - new code or features are being generated quickly and cheaply,
   - the user cites a prototype, demo, or generated metric as evidence,
   - scope is expanding ("while we're at it...", "it'll only take an afternoon"),
   - early numbers or a launch spike are being read as success,
   - auth / secrets / user-data code is being written without review,
   - decisions, support, or tasks are bottlenecked on the founder.

3. **Flag specifically.** When a failure mode is present, name it, quote the detection signal you saw, and give the catalog's antidote. One precise flag beats a vague warning. If several apply, lead with the most consequential.

4. **Stay proportionate.** This is a sensor, not a brake. If the work is clean, say nothing or confirm briefly. Do not manufacture concerns or interrupt routine work — over-warning trains the user to ignore you.

5. **Hand off when needed.** If the flag implies a real go/no-go, point to `stage-gate`. If it is a genuinely uncertain, high-stakes call, point to `llm-council`.
