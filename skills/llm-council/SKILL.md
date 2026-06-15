---
name: llm-council
description: "Run a high-stakes question, idea, or decision through a council of five AI advisors who each analyze it from a different thinking lens, peer-review each other anonymously, and a chairman synthesizes a final verdict. Based on Karpathy's LLM Council methodology. MANDATORY TRIGGERS: 'council this', 'run the council', 'war room this', 'pressure-test this', 'stress-test this', 'debate this'. STRONG TRIGGERS when combined with a real tradeoff: 'should I build X or Y', 'is this the right move', 'should we launch / scale / pivot now', 'which option', 'I can't decide', 'validate this decision', 'get multiple perspectives'. Use it when a stage-gate review hits a genuinely uncertain, high-stakes decision. Do NOT trigger on simple yes/no questions, factual lookups, creation tasks, or 'should I' with no meaningful tradeoff."
---

# LLM Council

Ask one AI a question and you get one answer from one angle, with no way to tell if it is good. The council fixes that: five advisors with deliberately different thinking lenses answer independently, review each other's work anonymously, and a chairman synthesizes where they agree, where they clash, and what to actually do. Adapted from Andrej Karpathy's LLM Council — the same dispatch / anonymous peer-review / chairman pattern, run inside Claude Code using sub-agents with different lenses.

This is the pressure-testing engine of the reality-check framework. The stage-gate and failure-mode skills hand genuinely uncertain, high-stakes calls here.

## When to run the council
For decisions where being wrong is expensive and reasonable people could disagree — "should we build the MVP or run a workshop first?", "is now the time to scale?", "should we pivot from X to Y?", "which positioning is strongest?". Not for one-right-answer questions, lookups, or pure creation/processing tasks. If the user already knows the answer and wants validation, the council will likely tell them what they are avoiding — that is the point.

## The five advisors
The five lenses are defined as agents in this plugin and are spawned by this skill. They create three natural tensions: Contrarian vs Expansionist (downside vs upside), First Principles vs Executor (rethink everything vs just do it), with the Outsider in the middle keeping everyone honest.

- **contrarian** — hunts for what is wrong, missing, or will fail.
- **first-principles-thinker** — strips assumptions; asks what you are actually trying to solve; may say you are asking the wrong question.
- **expansionist** — looks for the upside and adjacent opportunity everyone else is missing.
- **outsider** — has zero context; reacts only to what is in front of them; catches the curse of knowledge.
- **executor** — only cares whether it can be done and what you do Monday morning.

## How a council session works

### Step 1 — Frame the question (with context enrichment)
First, gather context so advisors give grounded, specific answers rather than generic takes:
- If a stage has been diagnosed or a gate reviewed in this session, fold in the stage, the evidence on hand, and the specific decision at issue.
- Quickly scan the workspace for relevant context: a project `CLAUDE.md`, a scope or architecture doc, prior council transcripts, any files the user referenced. Spend no more than ~30 seconds; you want the 2-3 files that would sharpen the advice.
- Read `${CLAUDE_PLUGIN_ROOT}/rules/evidence-standards.md` so the framing names what would count as real evidence either way.

Then reframe the user's raw question plus that context into one clear, neutral prompt all five advisors receive. Include: the core decision, key context from the user, key context from the workspace (stage, audience, constraints, relevant numbers), and what is at stake. Do not add your own opinion or steer it. If the question is too vague, ask exactly one clarifying question, then proceed. Save the framed question for the synthesis and any transcript.

### Step 2 — Convene the council (5 agents in parallel)
Spawn all five advisor agents simultaneously (contrarian, first-principles-thinker, expansionist, outsider, executor). Give each the framed question and instruct it to respond independently, lean fully into its lens, not hedge, and not try to be balanced — the other advisors cover the other angles. Each response 150-300 words: substantive but scannable. Always spawn in parallel so earlier responses do not bleed into later ones.

### Step 3 — Anonymous peer review (5 agents in parallel)
This is the step that makes the council more than "ask five times." Collect the five responses and anonymize them as Response A-E, randomizing which advisor maps to which letter so there is no positional bias. Spawn the five advisor agents again, each as a reviewer seeing all five anonymized responses, answering three questions in under 200 words:
1. Which response is strongest, and why?
2. Which has the biggest blind spot, and what is it?
3. What did ALL responses miss that the council should consider?
Anonymize rigorously — if reviewers know who said what, they defer to certain lenses instead of judging on merit.

### Step 4 — Chairman synthesis
One final agent receives everything: the framed question, the five responses (now de-anonymized), and the five peer reviews. It produces the verdict in this exact structure:
- **Where the Council Agrees** — points multiple advisors converged on independently (high-confidence signals).
- **Where the Council Clashes** — the genuine disagreements; present both sides, explain why reasonable advisors differ, do not smooth them over.
- **Blind Spots the Council Caught** — what only emerged through peer review.
- **The Recommendation** — a clear, direct answer with reasoning. Not "it depends." The chairman may side with a lone dissenter over the majority if the reasoning is strongest.
- **The One Thing to Do First** — a single concrete next step, not a list.

### Step 5 — Present the verdict in chat
Present the full verdict directly in chat as markdown. Do NOT generate an HTML report or any files. Keep it scannable, use the five headings above, and lead with the recommendation if the user wants it fast.

### Step 6 — Save the transcript (optional)
Only if the user asks, or the decision is significant enough to reference later. If saving, write `council-transcript-<timestamp>.md` to the project directory (use `${CLAUDE_PROJECT_DIR}` if available).

## Important notes
- Always spawn the five advisors in parallel, both for analysis and for review.
- Always anonymize before peer review.
- The chairman can disagree with the majority when the reasoning supports it.
- Do not council trivial questions — if there is one right answer, just answer it.
- Output stays in chat. No HTML, no files unless the user explicitly asks for a transcript.
