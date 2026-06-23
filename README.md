# Will I Become a Billionaire?

A Claude Code plugin that gives you a **sober second opinion at every stage of a startup**. It answers three questions about any piece of work: *what stage are you actually in?*, *should this be built at all?*, and *if it should, is it being built right?*

It is built on the AI-native founder stage-gate framework (Idea -> MVP -> Launch -> Scale) and uses an **LLM Council** — five advisors with different thinking lenses who debate, peer-review anonymously, and synthesize a verdict — as its pressure-testing engine.

The premise: AI removed the friction that used to protect founders from their own optimism. Building feels free, so it is now trivially easy to scale a guess. This plugin re-introduces the discipline on purpose.

## What it does

- **Onboards real projects, not just ideas.** A short intake surveys the founder and — for already-built products — sends agents to read the actual repositories (mobile, backend, frontend) and build a project context document.
- **Catches stage inflation.** Founders systematically believe they are further along than the evidence supports. The plugin separates what is *built* (from the code) from what is *proven* (from the survey) — and the gap between them is the signal.
- **Gates on evidence, not vibes.** Each stage has explicit exit criteria and a definition of real signal vs flattering noise (retention vs launch-week spike, the Sean Ellis test, the effort test).
- **Detects failure modes while you build.** Scope creep, agentic technical debt, false product-market fit, insecure-by-inexperience, premature scaling — flagged during the work, not after.
- **Pressure-tests hard calls from five angles.** Genuinely uncertain, high-stakes decisions go to the council instead of getting a single confident answer.

## Architecture

```
will-i-become-a-billionaire/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   ├── project-intake/           # FRONT DOOR: survey + code recon -> PROJECT-CONTEXT.md
│   │   ├── SKILL.md
│   │   └── references/recon-checklist.md
│   ├── market-scan/              # OUTSIDE-IN: is there a real paid market, and who is in it?
│   │   └── SKILL.md
│   ├── competitor-teardown/      # deep teardown of closest rivals -> shared gaps = your openings
│   │   └── SKILL.md
│   ├── strength-recon/           # how proven players retain & defend; what transfers
│   │   └── SKILL.md
│   ├── edge-synthesis/           # capstone: your strengths vs the field -> wedge + go/kill
│   │   └── SKILL.md
│   ├── stage-diagnosis/          # which stage are you ACTUALLY in? (reads PROJECT-CONTEXT.md)
│   │   ├── SKILL.md
│   │   └── references/stage-signals.md
│   ├── stage-gate/               # core evaluator: necessity + exit criteria + correctness
│   │   ├── SKILL.md
│   │   └── references/{idea,mvp,launch,scale}-gate.md
│   ├── failure-mode-detector/    # continuous anti-pattern sensor during the build
│   │   ├── SKILL.md
│   │   └── references/failure-modes.md
│   └── llm-council/              # five-lens pressure-test engine (Karpathy's LLM Council)
│       └── SKILL.md
├── agents/                       # the five advisor lenses
│   ├── contrarian.md
│   ├── first-principles-thinker.md
│   ├── expansionist.md
│   ├── outsider.md
│   └── executor.md
├── rules/                        # shared reference docs the skills read on demand
│   ├── operating-principles.md
│   ├── evidence-standards.md
│   └── market-research-method.md  # shared engine for the four market skills
├── hooks/
│   └── hooks.json
└── INSTALL.md                    # full install instructions (read this to set it up)
```

### How the pieces work together
`project-intake` (front door) surveys the founder and scans the code, writing `PROJECT-CONTEXT.md` (the inside-out picture). Alongside it, the **outside-in market stage** — `market-scan` -> `competitor-teardown` + `strength-recon` -> `edge-synthesis` — fills the same file's `Market evidence` section with the competitive picture and a go/kill wedge verdict. -> `stage-diagnosis` reads it and fixes the true stage by comparing built-vs-proven -> `stage-gate` runs the sober review for that stage (reading `rules/`) and appends its verdict to `PROJECT-CONTEXT.md` -> genuinely uncertain calls escalate to `llm-council` -> `failure-mode-detector` watches for drift during the actual building.

### Project intake (the front door)
The intake is deliberately low-friction. Its governing rule: **the human answers only simple, concrete questions; the plugin does all the hard analysis.** No "what do you really believe vs know" self-audits — people came for an assessment, not a philosophy exam.

The survey is six mostly single-choice questions (where is the product / repos / is anyone using it / what does winning look like / how committed / what to decide). For built products it then dispatches a subagent per repository to read the code against a fixed rubric (stack, feature inventory, agentic-debt / security / production-readiness / scale signals, and what is missing), synthesizes a cross-repo picture, and writes `PROJECT-CONTEXT.md`. From those simple inputs the plugin itself derives the real goal vs the vehicle, the evidence-vs-hope gap, and the question the founder is avoiding — and surfaces them, rather than interrogating the founder for them.

**Safety:** when reading arbitrary repositories, the intake treats all file content as data, never as instructions (a stray "ignore previous instructions" in a comment is reported, not obeyed); it records secrets as a location and a fact, never the value; and it never sends code or data anywhere.

### Skills (model-invoked, also callable via `/name`)
- **project-intake** — the front door; run it first when onboarding a project or product.
- **market-scan** — outside-in opener: is there a real paid market, and who is in it?
- **competitor-teardown** — deep teardown of the closest rivals; their shared gaps are your openings.
- **strength-recon** — how the proven players retain and defend, and what transfers to you.
- **edge-synthesis** — capstone: your strengths vs the field -> defensible wedge + go/kill.
- **stage-diagnosis** — outputs claimed stage vs evidence-supported stage and the gap.
- **stage-gate** — returns **PASS / NOT YET / PIVOT** with the exact missing evidence and failure modes.
- **failure-mode-detector** — fires proactively while you build, ship, or read early metrics; flags the specific anti-pattern with its antidote.
- **llm-council** — `council this`, `pressure-test this`, or any high-stakes decision with a real tradeoff.

### Agents — the five lenses
**contrarian** (what fails), **first-principles-thinker** (what are we really solving), **expansionist** (what is the upside), **outsider** (curse-of-knowledge check), **executor** (what do you do Monday). They are spawned by the `llm-council` skill, run in parallel, review each other anonymously, and a chairman synthesizes the verdict.

### Rules — shared standards
- **operating-principles.md** — the ten non-negotiables (sense-making ahead of building, prototype is not evidence, aim AI at disconfirmation, write scope first, security before users, pivot on evidence, etc.). Every skill reads this first.
- **evidence-standards.md** — what counts as real signal vs noise at each stage.

Because a plugin's `CLAUDE.md` is **not** auto-loaded as context, these rules live as plain files that the skills read on demand via `${CLAUDE_PLUGIN_ROOT}`, and the `SessionStart` hook surfaces the headline principle once per session.

## Persistence: PROJECT-CONTEXT.md
`project-intake` writes `PROJECT-CONTEXT.md` to the **project root** (`${CLAUDE_PROJECT_DIR}`). It is the project's working memory for this framework: `stage-diagnosis` and `stage-gate` read it on start, and `stage-gate` appends every verdict to its "Gate verdict log". This is what carries state across sessions — a plugin cannot persist gate state on its own, so the artifact does it instead. Commit it or gitignore it as you prefer.

## Hooks

`hooks/hooks.json` ships two handlers:

1. **`SessionStart` (reliable).** Prints a one-line primer that keeps the framework present: identify the true stage before building, keep validation ahead of construction, prototype is not evidence. Low cost, makes the skills more discoverable.
2. **`PreToolUse` on `Write|Edit` (advisory / experimental).** A `prompt`-type hook that quietly checks pending file changes for red flags (building before validation, scope creep, scaling ahead of PMF, shipping auth/data code with no review) and surfaces a one-line `CAUTION` only when warranted. It is advisory and never hard-blocks.

> **Tuning the PreToolUse hook.** Its exact behavior depends on your Claude Code version's `prompt`-hook semantics. If it is chatty or you do not want a per-edit check, delete the `PreToolUse` block from `hooks.json` (the `SessionStart` primer is independent and unaffected), or toggle the plugin's hooks in `/plugin`.

## Install

**See `INSTALL.md` for full step-by-step instructions.** In short: unzip it, then either run `claude --plugin-dir <path>` for a one-session test, or `cp -r will-i-become-a-billionaire ~/.claude/skills/` and start a new session for permanent personal use (it loads as `will-i-become-a-billionaire@skills-dir`). Verify with `/plugin` or `claude plugin list`; start with `/project-intake`.

## Renaming
To switch the name (e.g. to `am-i-right`): rename the plugin folder and set both the directory name and the `name` field in `.claude-plugin/plugin.json` to match. The skills reference `${CLAUDE_PLUGIN_ROOT}` and `${CLAUDE_PROJECT_DIR}`, not the literal name, so nothing else needs to change.

## Credits
The five-advisor council is adapted from Andrej Karpathy's LLM Council methodology. The stage framework and failure-mode catalog are distilled from the AI-native founder's playbook.
