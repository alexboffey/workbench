# Setting up a new Mac (agent runbook)

For an agent told "set up my machine from workbench". Work through the steps in order. Report what failed rather than working around it.

## 1. Check what only the human can do

Stop and ask the user to do these first if they are missing. Each needs a password, a browser login or a GUI prompt.

- Homebrew: `command -v brew`. If it's missing, have the user run `! /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` (it needs sudo).
- App Store: the user must be signed in (App Store app > Sign In) or the `mas` line for Magnet fails.
- GitHub auth: `gh auth status` (after the brew step) or a working SSH key. Only needed for pushing. Cloning workbench works over HTTPS.

## 2. Run bootstrap

```sh
git clone https://github.com/alexboffey/workbench.git ~/Projects/workbench
cd ~/Projects/workbench
./bin/bootstrap
```

That runs every step: `brew chrome macos bin fonts zsh git vim nvim ghostty vscode linearmouse agents mcp skills`. It is idempotent. If a step fails, fix the cause and re-run that step alone (`./bin/bootstrap vscode`). Lines starting `skipped:` or `NOTE:` are expected on a fresh machine. Read them and carry them into the checklist below.

Casks for apps that were installed by hand fail in `brew bundle`. That is harmless.

## 3. Hand the user this checklist

None of these can be automated. Tell the user which ones are still outstanding.

1. Add the secrets listed in the readme to `~/.zshrc` (never in this repo, it is public).
2. Log in: `claude` (then `/mcp` for Neon, granola, posthog, context7, postman, resend, github), `gh auth login`, Obsidian Sync, Granola, Chrome. Restart Chrome, enable the Claude extension when it asks, and sign in to it with the same account as Claude Code.
3. Give Ghostty, LinearMouse and Magnet Accessibility permission (System Settings > Privacy & Security > Accessibility). Give Ghostty Full Disk Access so agents can read `~/Documents`.
4. Once the Obsidian vault has synced to `~/Documents/Obsidian Vault`, link the tone of voice: `./bin/agent-setup --tone "$HOME/Documents/Obsidian Vault/ab/meta/Work Tone of Voice.md"`.
5. Install Ableton Live by hand (not in the Brewfile, it's licensed). For the capcut MCP, open CapCut once, then run `./bin/bootstrap capcut`.
6. Open `nvim` once so lazy.nvim installs plugins, and restart Claude Code so it reinstalls the plugins in `settings.json`.
7. Log out and back in so the key repeat settings from the `macos` step take effect.
8. Optional: clone `~/Projects/ai-agents` and re-link its skills (see the readme's skill inventory).
