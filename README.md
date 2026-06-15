# Will I Become a Billionaire?

A Claude Code plugin that gives you a **sober second opinion at every stage of a startup**. It answers three questions about any piece of work: *what stage are you actually in?*, *should this be built at all?*, and *if it should, is it being built right?*

It is built on the AI-native founder stage-gate framework (Idea → MVP → Launch → Scale) and uses an **LLM Council** — five advisors with different thinking lenses who debate, peer-review anonymously, and synthesize a verdict — as its pressure-testing engine.

The premise: AI removed the friction that used to protect founders from their own optimism. Building feels free, so it is now trivially easy to scale a guess. This plugin re-introduces the discipline on purpose.

## What it does

- **Catches stage inflation.** Founders systematically believe they are further along than the evidence supports. The plugin separates where you *think* you are from where the *evidence* puts you.
- **Gates on evidence, not vibes.** Each stage has explicit exit criteria and a definition of real signal vs flattering noise (retention vs launch-week spike, the Sean Ellis test, the effort test).
- **Detects failure modes while you build.** Scope creep, agentic technical debt, false product-market fit, insecure-by-inexperience, premature scaling — flagged during the work, not after.
- **Pressure-tests hard calls from five angles.** Genuinely uncertain, high-stakes decisions go to the council instead of getting a single confident answer.

## Architecture

```
will-i-become-a-billionaire/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   ├── stage-diagnosis/          # entry point: which stage are you ACTUALLY in?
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
│   └── evidence-standards.md
└── hooks/
    └── hooks.json
```

### How the pieces work together
`stage-diagnosis` fixes the true stage → `stage-gate` runs the sober review for that stage (reading `rules/` for the standards) → genuinely uncertain calls escalate to `llm-council` → `failure-mode-detector` watches for drift during the actual building → `hooks` keep the frame present at the tool level.

### Skills (model-invoked, also callable via `/name`)
- **stage-diagnosis** — runs before anything else; outputs claimed stage vs evidence-supported stage and the gap.
- **stage-gate** — returns **PASS / NOT YET / PIVOT** with the exact missing evidence and failure modes.
- **failure-mode-detector** — fires proactively while you build, ship, or read early metrics; flags the specific anti-pattern with its antidote.
- **llm-council** — `council this`, `pressure-test this`, or any high-stakes decision with a real tradeoff.

### Agents — the five lenses
**contrarian** (what fails), **first-principles-thinker** (what are we really solving), **expansionist** (what is the upside), **outsider** (curse-of-knowledge check), **executor** (what do you do Monday). They are spawned by the `llm-council` skill, run in parallel, review each other anonymously, and a chairman synthesizes the verdict.

### Rules — shared standards
- **operating-principles.md** — the ten non-negotiables (sense-making ahead of building, prototype ≠ evidence, aim AI at disconfirmation, write scope first, security before users, pivot on evidence, etc.). Every skill reads this first.
- **evidence-standards.md** — what counts as real signal vs noise at each stage.

Because a plugin's `CLAUDE.md` is **not** auto-loaded as context, these rules live as plain files that the skills read on demand via `${CLAUDE_PLUGIN_ROOT}`, and the `SessionStart` hook surfaces the headline principle once per session.

## Hooks

`hooks/hooks.json` ships two handlers:

1. **`SessionStart` (reliable).** Prints a one-line primer that keeps the framework present: identify the true stage before building, keep validation ahead of construction, prototype is not evidence. Low cost, makes the skills more discoverable.
2. **`PreToolUse` on `Write|Edit` (advisory / experimental).** A `prompt`-type hook that quietly checks pending file changes for red flags (building before validation, scope creep, scaling ahead of PMF, shipping auth/data code with no review) and surfaces a one-line `CAUTION` only when warranted. It is advisory and never hard-blocks.

> **Tuning the PreToolUse hook.** Its exact behavior depends on your Claude Code version's `prompt`-hook semantics. If it is chatty or you do not want a per-edit check, delete the `PreToolUse` block from `hooks.json` (the `SessionStart` primer is independent and unaffected), or toggle the plugin's hooks in `/plugin`.

## Known limitation: no cross-session gate state
A plugin cannot reliably persist "this stage's gate has passed" between sessions. So enforcement is by **nudge and review**, not a hard state machine: the hooks prime the frame and the skills do the judging when invoked. If you want hard gating, record gate verdicts in your project's own `CLAUDE.md` or a `VALIDATION.md` the skills can read.

## Install

For quick local testing, load the plugin directory for a session:

```bash
claude --plugin-dir /path/to/will-i-become-a-billionaire
```

To make it always available, drop it under a skills directory as a skills-dir plugin (it loads as `will-i-become-a-billionaire@skills-dir` on the next session):

```bash
cp -r will-i-become-a-billionaire ~/.claude/skills/
```

For team distribution, publish it through a plugin marketplace and `claude plugin install`. Validate before shipping:

```bash
claude plugin validate /path/to/will-i-become-a-billionaire --strict
```

## Renaming
To switch the name (e.g. to `am-i-right`): rename the plugin folder and set both the directory name and the `name` field in `.claude-plugin/plugin.json` to match. The skills reference `${CLAUDE_PLUGIN_ROOT}`, not the literal name, so nothing else needs to change.

## Credits
The five-advisor council is adapted from Andrej Karpathy's LLM Council methodology. The stage framework and failure-mode catalog are distilled from the AI-native founder's playbook.
