# Market Research Method

How to run an outside-in research probe so its findings are trustworthy enough to gate on. The four market skills — `market-scan`, `competitor-teardown`, `strength-recon`, `edge-synthesis` — all read this file; the engine is defined once here. For *what counts* as a real market signal, see `evidence-standards.md` (§ "Market evidence: signal vs noise").

## The loop
Every probe follows the same five steps: decompose → fan out → verify → record survivors → synthesize.

### 1. Decompose into angles
Break the question into 4–6 concrete research angles before searching (e.g. direct competitors, adjacent paid precedent, demand threads, free-substitute counter-signal). One blind angle per agent beats one agent doing everything — the angles should not see each other's work.

### 2. Fan out — parallel subagents
Spawn one research subagent per angle, in parallel — the same dispatch pattern `llm-council` uses. Each searches the web and returns what it found. **Portability rule:** this must work with plain subagents and the web tools. A deep-research / Workflow harness, where available, is an optional accelerator for the fan-out and verification — never a requirement.

### 3. Free-text reports, not rigid schemas
Instruct research agents to return a tight free-text (markdown) report, NOT a strict structured object. Forcing long research output through an all-required schema makes agents stuff the whole report into one field and fail repeatedly. The calling skill does the synthesis from the free-text reports.

### 4. Adversarial verification (mandatory)
A claim is not evidence until it has survived an attempt to refute it. For each load-bearing claim, get independent skeptical reviews (default three; ≥2 "refuted" kills the claim). This is the step that removes plausible-but-false findings — the kind a supportive synthesis would quietly keep. Per operating principle #3, aim the AI at disconfirmation here, not support.

### 5. go/kill discipline
Decide the threshold that would change the verdict BEFORE the run, so you cannot rationalize the result afterward. State it, judge against it, record only verified survivors.

## Practical limits
- **Keep fan-out lean.** A few focused agents, not dozens — large fan-outs exhaust the session budget mid-run and lose the synthesis step. Scope to the few angles that actually move the verdict.
- **Cite sources.** Every recorded claim carries its source and whether it was independently verified.
- **Record into the artifact, not raw dumps.** Write verified findings into the `## Market evidence` section of `${CLAUDE_PROJECT_DIR}/PROJECT-CONTEXT.md` — synthesized, sourced, never the raw agent transcripts.
