# Installing "Will I Become a Billionaire?"

A Claude Code plugin. Pick one of the three paths below. Commands are for macOS / Linux; on Windows use `%USERPROFILE%\.claude\skills\` in place of `~/.claude/skills/`.

## 0. Prerequisites
- Claude Code installed and working — check with `claude --version`. Use a recent version; plugins and the `prompt`-type hook rely on current releases.
- The plugin folder unzipped somewhere stable, for example:

  ```bash
  unzip will-i-become-a-billionaire.zip -d ~/code/claude-plugins
  # -> ~/code/claude-plugins/will-i-become-a-billionaire
  ```

## 1. Try it for one session (no install)
Fastest way to kick the tires. Loads the plugin only for that session:

```bash
claude --plugin-dir ~/code/claude-plugins/will-i-become-a-billionaire
```

Then in the session, run `/project-intake` (or just describe your project).

## 2. Install for personal use — recommended (always on, every project)
Drop it into your personal skills directory. It loads automatically on the next session as a plugin named `will-i-become-a-billionaire@skills-dir`:

```bash
mkdir -p ~/.claude/skills
cp -r ~/code/claude-plugins/will-i-become-a-billionaire ~/.claude/skills/
```

Start a **new** Claude Code session (it loads on next launch). Personal scope means it is available in every project, and its hooks and agents load with no trust prompt.

## 3. Share with a team (marketplace)
To distribute to others, host the plugin in a marketplace and have teammates add it, then install:

```bash
# teammate side
claude plugin marketplace add <you>/<your-marketplace-repo>
claude plugin install will-i-become-a-billionaire@<your-marketplace>
```

A marketplace is just a repo with a `.claude-plugin/marketplace.json` listing one or more plugins under a `plugins/` folder. See the Claude Code "Plugin marketplaces" docs for the manifest format.

## Verify it loaded
- In a session: `/plugin` — it should appear, enabled.
- CLI list: `claude plugin list`
- Component inventory + token cost: `claude plugin details will-i-become-a-billionaire`
- If something is off: `claude --debug` (shows plugin load and any manifest/hook errors)
- Validate manifest and frontmatter: `claude plugin validate ~/.claude/skills/will-i-become-a-billionaire --strict`

## Use it
- Start at the front door: `/project-intake` — or just tell Claude about your project, idea, or repo and it should trigger.
- The skills also auto-trigger from natural phrasing, or call them directly: `/stage-diagnosis`, `/stage-gate`, `/failure-mode-detector`, `/llm-council` (also `council this` / `pressure-test this`).

## Updating / reloading
- Edits to a skill's `SKILL.md` take effect immediately in the running session.
- Edits to hooks, agents, or the manifest need `/reload-plugins` (or restart Claude Code).
- If you copy a new version into `~/.claude/skills/`, start a fresh session or run `/reload-plugins`.

## Gotchas
- It appears on the **next** session after copying, not the current one.
- The project-scope variant (putting it in `<project>/.claude/skills/` instead of `~/.claude/skills/`) loads only from the directory you launch Claude Code in, and only after you trust the workspace. For always-on use, prefer `~/.claude/skills/` (personal scope).
- The `PreToolUse` hook is advisory and experimental; if it is chatty, delete that block from `hooks/hooks.json` (the `SessionStart` primer is unaffected).

## Uninstall
- Delete the folder: `rm -rf ~/.claude/skills/will-i-become-a-billionaire`
- Or disable without deleting: `claude plugin disable will-i-become-a-billionaire@skills-dir`
