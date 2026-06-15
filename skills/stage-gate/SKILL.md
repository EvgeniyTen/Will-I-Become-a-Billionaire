---
name: stage-gate
description: "Run a sober gate review of a startup stage: decide whether the work should be built at all, whether the stage's exit criteria are genuinely met, and whether what exists is built correctly. Use this skill whenever the user asks whether they are ready to move forward, ship, launch, raise, or scale; whether a feature or project is worth building; whether they have product-market fit; or asks for a review, gate check, or go/no-go on a stage. This is the core evaluator of the plugin. It reads a per-stage criteria file and returns a Pass / Not yet / Pivot verdict with the exact evidence gaps. Pair it with stage-diagnosis (run first to fix the stage) and llm-council (for genuinely uncertain, high-stakes calls)."
---

# Stage Gate

The plugin's core evaluator. For a given stage it answers three questions, in order:

1. **Necessity** — should this be built at all? (Or, for a whole stage: is advancing justified, or are you about to scale a guess?)
2. **Exit criteria** — are the stage's gates genuinely met by real evidence?
3. **Implementation correctness** — is what exists built the right way, or are the stage's failure modes already present?

## Procedure

1. **Read the project's memory, if it exists.** If `${CLAUDE_PROJECT_DIR}/PROJECT-CONTEXT.md` is present, read it — its "Gate signals", "Evidence on record", and "What is built" sections pre-fill much of what the checks below ask for. If it is absent and the user has a real project, consider running `project-intake` first.

2. **Fix the stage.** If the true stage is not already established, run `stage-diagnosis`. A gate review against the wrong stage is worthless.

3. **Load the standards.** Read `${CLAUDE_PLUGIN_ROOT}/rules/operating-principles.md` and `${CLAUDE_PLUGIN_ROOT}/rules/evidence-standards.md`.

4. **Load the matching gate file.** Read exactly one of:
   - `${CLAUDE_PLUGIN_ROOT}/skills/stage-gate/references/idea-gate.md`
   - `${CLAUDE_PLUGIN_ROOT}/skills/stage-gate/references/mvp-gate.md`
   - `${CLAUDE_PLUGIN_ROOT}/skills/stage-gate/references/launch-gate.md`
   - `${CLAUDE_PLUGIN_ROOT}/skills/stage-gate/references/scale-gate.md`

5. **Run the three checks** using that gate file:
   - **Necessity check** — apply the file's "should this exist" questions. If the honest answer is no, stop here and say so; do not proceed to implementation quality on something that should not be built.
   - **Exit-criteria check** — walk the gate's exit conditions one by one. For each, demand the specific evidence the evidence-standard requires (use PROJECT-CONTEXT.md where it already answers them). Mark each met / not met / unknown.
   - **Implementation check** — walk the gate's failure modes and look for each in the actual work, the recon signals, or the user's description.

6. **Aim AI at disconfirmation.** Per the operating principles, do not assemble a supportive case. Actively look for the evidence that the gate is NOT met and the failure modes that ARE present. If you find yourself building the optimistic case, stop and invert.

7. **Escalate genuine uncertainty.** If a specific decision inside the review is high-stakes and the evidence genuinely points both ways, hand it to the `llm-council` skill rather than forcing a verdict.

8. **Deliver the verdict.** End with one of:
   - **PASS** — exit criteria met by real evidence; name what carries forward.
   - **NOT YET** — list the specific missing evidence and the failure modes to fix before advancing. Be concrete, not vague.
   - **PIVOT / RECONSIDER** — the necessity check failed or the evidence points elsewhere; name what the data is actually saying and what to do instead.

   Never return "it depends." If the answer is genuinely mixed, say exactly which parts pass, which do not, and what single piece of evidence would resolve it.

9. **Record the verdict.** If `${CLAUDE_PROJECT_DIR}/PROJECT-CONTEXT.md` exists, append a line to its "Gate verdict log": date, stage, verdict, and the key evidence gaps. This is how the framework remembers across sessions.
