# Editor & Terminal Setup

My macOS development environment: shell, fonts, terminal, editors, and Claude Code config, plus the scripts that install and drive them.

## New laptop

```sh
git clone https://github.com/alexboffey/workbench.git ~/Projects/workbench
cd ~/Projects/workbench
./bin/bootstrap
```

That does everything below in one go, apps included. To hand the whole thing to an agent, point it at [`SETUP.md`](SETUP.md), which also lists what only you can do (Homebrew's sudo prompt, logins, macOS permissions).

It is idempotent, so re-running it after a `git pull` is the way to sync a second machine. Anything it would overwrite is copied to `<file>.backup-<timestamp>` first, and any step whose app is missing is skipped with a note rather than failing.

Run individual steps by name:

```sh
./bin/bootstrap fonts vscode      # just those two
```

| Step | Installs | To |
|---|---|---|
| `brew` | everything in `Brewfile`: CLIs, apps (Ghostty, VS Code, Obsidian, Granola, Chrome, CapCut…), global npm packages | Homebrew |
| `chrome` | the Claude extension, from the Chrome Web Store on Chrome's next launch | `~/Library/Application Support/Google/Chrome/External Extensions` |
| `macos` | Dock (36px, autohide, no recents, minimise into app icon), Finder (path and status bar, list view), fast key repeat, battery percentage in the menu bar, Magnet shortcuts (`macos/magnet.plist`) with macOS edge-drag tiling off | `defaults write` |
| `bin` | `bootstrap`, `agent-setup`, `claude-setup`, `dev`, `persona`, `theme-toggle`, `ws`, `workbench` (symlinked, so `git pull` updates them) | `~/.local/bin` |
| `fonts` | Fira Code + 5 Monaspace variable fonts | `~/Library/Fonts` |
| `zsh` | `.zshrc` | `~/.zshrc` |
| `git` | `.gitconfig` | `~/.gitconfig` |
| `vim` | `.vimrc` | `~/.vimrc` |
| `nvim` | kickstart-based config + `lazy-lock.json` | `~/.config/nvim` |
| `ghostty` | config + the noctis themes | `~/Library/Application Support/com.mitchellh.ghostty`, `~/.config/ghostty/themes` |
| `vscode` | `settings.json` + every extension in `extensions.txt` | `~/Library/Application Support/Code/User` |
| `linearmouse` | config that reverses scrolling for external mice only (trackpad stays natural) | `~/.config/linearmouse` |
| `agents` | shared Claude Code and Codex config, skills | `~/.claude`, `~/.codex`, `~/.agents/skills` |
| `mcp` | user-scope MCP servers: Neon, cloudflare-docs, granola, posthog, ableton | `~/.claude.json` |
| `skills` | third-party skills: humanizer, impeccable, vercel-react-best-practices, general-counsel-advisor | `~/.claude/skills`, `~/.agents/skills` |
| `capcut` | opt-in, only runs by name: the capcut MCP server, cloned to `~/Projects/capcut-mcp-kit` and built | `~/.claude.json` |

### Prerequisites

Only Homebrew, because its installer needs sudo:

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

The `brew` step installs the rest from `Brewfile`, the `zsh` step installs oh-my-zsh unattended, and the `vscode` step links the `code` CLI itself. Magnet comes from the App Store via `mas`, so sign in to the App Store before running bootstrap. Regenerate the Brewfile by hand rather than with `brew bundle dump`, which drags in every one-off install.

### Afterwards

1. **Fill in the secrets.** Add `export` lines for `GH_REGISTRY_PACKAGES`, `LINEAR_API_KEY`, `GEMINI_API_KEY` and `GITHUB_PERSONAL_ACCESS_TOKEN` (the Claude GitHub plugin needs it). They go in the local `~/.zshrc` only, because this repo is public.
2. **Grant Accessibility permission** to Ghostty (System Settings → Privacy & Security → Accessibility) so `theme-toggle` can reload it.
3. **Open Neovim once** so lazy.nvim installs plugins against the committed lockfile.
4. **Launch Claude Code once** so it reinstalls the plugins declared in `claude/settings.json`, then log in to the MCP servers with `/mcp`.

## theme-toggle

`bin/theme-toggle` flips VS Code, Ghostty and Obsidian between light and dark in one go:

| | VS Code | Ghostty | Obsidian |
|---|---|---|---|
| dark | Aura Dark | Aura | dark base scheme |
| light | Noctis Lux | noctis-lux | light base scheme |

It edits `workbench.colorTheme` in VS Code's `settings.json` (applied live by VS Code) and `theme =` in `~/Library/Application Support/com.mitchellh.ghostty/config.ghostty`, then reloads Ghostty by clicking its "Reload Configuration" menu item via AppleScript. For Obsidian it sets `theme` (`obsidian`/`moonstone`) in the vault's `.obsidian/appearance.json` and leaves the community theme alone. The vault defaults to `~/Documents/Obsidian Vault`, override with `OBSIDIAN_VAULT`.

Installed by `bootstrap` (steps `bin`, `ghostty`, `vscode`). It needs Accessibility permission for whichever app you run it from (System Settings → Privacy & Security → Accessibility → add Ghostty). Without that the themes still switch, you just have to press cmd+shift+, in Ghostty yourself.

```sh
theme-toggle
```

Run it again to switch back.

## persona

`bin/persona` switches the chat register Claude Code uses when talking to me. Persona files live in `claude/personas/`; the active one is symlinked to `~/.claude/active-persona.md`, which `~/.claude/CLAUDE.md` imports (same symlink pattern as the `tone` command uses for tone-of-voice). Personas only affect chat: code, commits, PRs, and anything Claude drafts as me are untouched.

```sh
persona            # list personas, show active
persona geezer     # east-end geezer, no rhyming slang
persona standard   # plain senior-engineer register
```

New personas are just markdown files: drop `claude/personas/<name>.md` in and `persona <name>` picks it up. Switches apply to new Claude Code sessions.

## workbench

`bin/workbench <command> [args]` runs any script in `bin/` by name, e.g. `workbench ws ab` or `workbench theme-toggle`. Run it with no arguments to list commands with the description from each script's header comment. New utilities only need a file in `bin/`. The standalone commands still work too.

## ws

`bin/ws <name>` opens a new Ghostty window from `ghostty/workspaces/<name>`. Each line is one tab: `title | directory | command`. The tab is split left/right, with the command on the left (default `cl --continue`, i.e. bypass permissions) and a plain shell on the right. Run `ws` with no name to list workspaces.

```sh
ws ab
```

Add a workspace by dropping another file into `ghostty/workspaces/`. Uses Ghostty's AppleScript support (1.3+). Tab colours can't be scripted yet, so set those by right-clicking the tab.

## dev

`bin/dev` opens (or reattaches to) a tmux session named `dev`, four panes: nvim top-left, two plain terminals below it, and `claude` down the right-hand quarter. Run it from the project directory you want to work in. Requires tmux.

```sh
dev
```

## Shell

`zsh/.zshrc` — oh-my-zsh with the `agnoster` theme, a `prompt_context` override that puts a random emoji in the prompt, PATH entries for bun, pnpm, nvm, Antigravity and `~/.local/bin`, `ulimit -n 65536` (the macOS default of 256 is too low for Claude Code), and `alias cl='claude --dangerously-skip-permissions'`.

API keys go in the local `~/.zshrc` only, never here.

`git/.gitconfig` — identity, `pull.rebase = false`, and a `git recents` alias listing the last five branches checked out.

## Fonts

`fonts/` holds the variable-font (`VarVF`) builds, one file per family covering every weight, width and slant:

- **Fira Code** — the Ghostty terminal font (`font-family = Fira Code` at 15pt)
- **Monaspace** Argon, Krypton, Neon, Radon, Xenon — GitHub's family, used in VS Code

## Terminal (Ghostty)

`ghostty/config` is the whole terminal config: theme, font family, font size. It installs to `~/Library/Application Support/com.mitchellh.ghostty/config.ghostty`, which is also the file `theme-toggle` rewrites.

`ghostty/themes/` holds the three Noctis themes (`noctis-lux`, `noctis-lilac`, `noctis-minimum`) that don't ship with Ghostty. They go to `~/.config/ghostty/themes/`, where Ghostty picks up custom themes by filename. Aura is built in, so it isn't vendored here.

Ghostty has no reload CLI on macOS, so config changes need cmd+shift+, in the app (or `theme-toggle`, which clicks the menu item for you).

`window-save-state = always` brings windows, tabs and their folders back after a quit. It does not restart what was running in them, so long-running Claude sessions die with the app. Use `ws` (above) to rebuild a set of tabs and resume Claude in each.

`ghostty/workspaces/` holds the `ws` workspace files, one per workspace. `ab` is my main set of six project tabs.

## VS Code

`vscode/settings.json` — the full user settings: Aura Dark theme, Material icon theme, Monaspace Neon Var at 15pt with the `ss01`–`ss08` texture-healing sets and `calt`/`dlig` enabled, Fira Code as fallback, format-on-save via Prettier for every web language, SQLTools connections for the local Postgres databases (dojo on 5433, systems lab on 5432; passwords for anything real are asked on connect), and a pile of notification and telemetry noise turned off.

`vscode/extensions.txt` — every installed extension as a runnable `code --install-extension` line, so the file doubles as the install script. Regenerate it after adding extensions:

```sh
code --list-extensions | sed 's|^|code --install-extension |' > vscode/extensions.txt
```

## Vim & Neovim

`vim/.vimrc` is the minimal fallback for plain `vim`: syntax on, dark background, 4-space soft tabs.

`nvim/` is the real editor config, a copy of `~/.config/nvim`. Based on [kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim) (`lazy` branch, Neovim 0.11 compatible) with personal additions in `lua/custom/plugins/`: catppuccin, nvim-tree, lualine, vim-tmux-navigator, markdown-preview. `lazy-lock.json` is committed, so a fresh machine gets the exact same plugin versions — just open `nvim` once after installing and lazy.nvim does the rest.

## Claude Code

`claude/` holds my global Claude Code config, a snapshot of `~/.claude` on my main machine. `bin/claude-setup` installs it.

What's in it:

- `CLAUDE.md` — global instructions (writing style, persona import, vault organisation)
- `AGENTS.md`: where agents capture knowledge
- `settings.json` / `settings.local.json` — model, hooks, plugins, permissions (no secrets)
- `agents/`: six read-only reviewers kept from ECC (TypeScript, React, security, database, a11y, silent failures)
- `commands/`: personal slash commands (`update-goals`)
- `hooks/`: hook scripts (worktree placement, devtools cleanup)
- `mcp-configs/mcp-servers.json` — MCP server catalogue, all credentials are `YOUR_*_HERE` placeholders
- `removed.txt`: paths workbench used to install. Setup deletes them from `~/.claude`, so a removal sticks on machines that already have them
- `skills/`: skills that live only in `~/.claude`: `web-hooks`, `learning-plan` and `learning-retro` (Claude as a teacher for practice repos, see the vault note `Learning With Claude`), and `short-form-video` (scripting, shooting and CapCut MCP editing for reels, with a pre-export audit script)
- `personas/` — chat personas, managed by `bin/persona` (see above)

Deliberately not included:

- Work-internal skills and commands (GEEIQ-specific; this repo is public)
- Skills symlinked from other repos (`~/Projects/ai-agents`, the Obsidian vault) — tracked there
- Third-party skills that install and update themselves (see below)
- Machine state: sessions, history, caches, plugin installs, memory, `~/.claude.json` (holds OAuth tokens)

`bin/claude-setup` does the install on its own if you don't want the full bootstrap. It uses the shared installer in Claude-only mode. Existing settings take precedence, attribution is disabled, and missing support files are installed. Files changed by the installer get timestamped backups. New Claude Code sessions pick it up.

### Plugins

Plugins aren't vendored either. `claude/settings.json` declares them under `enabledPlugins` and `extraKnownMarketplaces`, and Claude Code reinstalls them from those declarations on first launch. Currently enabled: github, chrome-devtools-mcp, frontend-design, playwright, context7, typescript-lsp, mattpocock-skills, postman, stripe, resend (official marketplace) plus `ponytail` from `DietrichGebert/ponytail`. `typescript-lsp` needs `npm i -g typescript-language-server typescript`.

### Third-party Claude skills

These live under `~/.claude/skills/` on my machine but are **not** in this repo, because each one self-updates and vendoring it would just pin a stale fork. `./bin/bootstrap skills` installs any that are missing: humanizer (`blader/humanizer`), impeccable, vercel-react-best-practices, and general-counsel-advisor (`alirezarezvani/claude-skills`). last30days used to be on the list but was dropped after being flagged as dangerous, and the step deletes it from machines that have it.

ECC (everything-claude-code) used to be vendored here wholesale. It was cut in Dec 2026: its always-on rules contradicted ponytail and mattpocock-skills, and its 64 agents and 85 commands pushed real skill descriptions out of the listing budget. mattpocock-skills (`tdd`, `code-review`, `pr`, `research`) and the built-in `/code-review` and `/security-review` cover the same ground.

### Skill inventory

`~/.claude/skills/` is mostly symlinks. Each skill is tracked in the repo it belongs to and linked into Claude's global dir, so this repo only vendors what has no other home:

| Source | Skills | How it gets there |
|---|---|---|
| This repo (`claude/skills/`) | `web-hooks` | `bin/claude-setup` copies it |
| This repo (`claude/skills/`) | `learning-plan`, `learning-retro`, `short-form-video` | symlinked from this repo, so edits here go live (`bin/claude-setup` would replace the links with copies) |
| `~/Projects/ai-agents` | `claude-skill-creator`, `code-standards-skill`, `documentation-skill` | symlinked from that repo |
| Obsidian vault (`.claude/skills/`) | `obsidian-note`, `organise`, `find-stocks`, `stock-sentiment` and the other `ov-*` personal-vault skills | symlinked from the vault |
| Work repos | repo-local skills (a11y audits, token migration, release and QA workflows) | symlinked from each repo; GEEIQ-internal, never vendored here |
| Third-party | `impeccable`, `humanizer`, `vercel-react-best-practices`, `general-counsel-advisor` | `./bin/bootstrap skills` |

Recreating the symlinks is manual on a new machine: clone the source repo, then `ln -s <repo>/skills/<name> ~/.claude/skills/<name>`.

### Voice: persona vs tone

Two separate layers, both driven by symlinks that `~/.claude/CLAUDE.md` references:

- **Persona** is how Claude talks *to me* in chat. `bin/persona` (documented above) points `~/.claude/active-persona.md` at a file in `claude/personas/`. Chat only; never leaks into code or drafts.
- **Tone of voice** is how Claude writes *as me* to other people (Slack, PRs, Linear, email). A `tone` command points `~/.claude/active-tone-of-voice.md` at one of the `* Tone of Voice.md` docs in my Obsidian vault (`ab/meta/`); those docs hold real openers, closers, sentence rhythm, and verbatim examples from messages I've actually sent. CLAUDE.md instructs Claude to load that file before drafting anything outbound. The `tone` script and the tone docs live in the vault repo, not here, because the docs contain personal writing samples. CLAUDE.md's banned list (em dashes, stock AI phrasing) outranks whatever the tone file shows.

### Other customisations

- `CLAUDE.md`: writing-style rules with a hard banned list, drafting rules, git worktree conventions, Obsidian vault routing
- `hooks/create-worktree.sh`: `WorktreeCreate` hook that puts worktrees in `.worktrees/<repo>/<name>` next to the clone and prefixes branches `boff/`
- `commands/`: personal slash commands (`update-goals`)
- `personas/`: currently `geezer` and `standard`

## Shared Claude Code and Codex setup

Run `./bin/agent-setup` from this repo. Python 3 is required. Run `./bin/test-agent-setup` to check it in a temporary home. It installs Claude defaults, preserves existing settings, disables Claude commit and PR attribution, and adds a managed section to Codex's global `AGENTS.md`. The Codex section uses the writing, persona, tone and worktree guidance in `claude/CLAUDE.md`. Existing instructions outside that section are preserved. If the existing global Git commit hook has the Claude attribution filter, setup broadens it to strip every `Co-authored-by` trailer while retaining the rest of the hook. Git cryptographic signing is unchanged.

```sh
./bin/agent-setup
./bin/agent-setup --client codex
./bin/agent-setup --list-mcps
./bin/agent-setup --mcp context7 --mcp chrome-devtools --mcp neon
./bin/agent-setup --tone "$HOME/Documents/Obsidian Vault/ab/meta/Work Tone of Voice.md"
```

`./bin/bootstrap agents` runs the same setup; the full bootstrap includes it. `claude-setup` remains available for Claude-only installation. The CLIs themselves must already be installed for MCP registration.

Skills are linked into `~/.agents/skills` from the local Claude skills directory, workbench and locally installed Claude plugins. This includes installed plugins that are currently disabled in Claude. Complete folders stay at their source so scripts and relative references remain available. Existing Codex skills are kept; different skills with the same directory name receive a source prefix. Run setup again after installing or updating Claude plugins. A fresh machine gets workbench's skills; skills from other repos and plugin installs require those sources to be installed locally first.

Linking a skill makes its instructions available. It does not provide Claude-only tools, hooks or connectors. Browser, document, synced and plugin skills may need their dependencies adapted before they work in Codex. The setup does not copy OAuth sessions, logs, memory or private tone documents into the repo.

The tone option links your private document at `~/.claude/active-tone-of-voice.md`. Codex reads that same path when drafting as you. An existing link or file is preserved; change it locally if you want a different tone. Persona changes through `persona` apply to both clients on their next session.

### MCPs

The catalogue lives in `claude/mcp-configs/mcp-servers.json`. The shared installer also knows the endpoints from the locally inspected Neon, Stripe, Resend, Postman, Linear, Netlify and Chrome DevTools integrations. GitHub uses its remote MCP endpoint rather than the catalogue's older npm package.

No MCP is registered unless requested with `--mcp NAME`. Registration adds a missing server to both clients and preserves an existing server with that name. Entries containing credential or project-path placeholders require local configuration first. The script does not register every service automatically.

For remote services that support OAuth, authenticate after registration:

```sh
codex mcp login neon
codex mcp login stripe
codex mcp list
claude mcp list
```

Use Claude's `/mcp` screen for its authentication. For Codex servers requiring API tokens, configure `bearer_token_env_var` for HTTP or `env_vars` for local processes in `~/.codex/config.toml`, and provide those variables to the client process. Desktop apps may need their environment configured separately. Keep credentials out of this repo. The catalogue is an inventory of configuration examples, not a claim that every provider has been tested.

Start with Context7 (library docs), Chrome DevTools (browser debugging), and the service integrations you use. Filesystem and sequential-thinking servers are optional. Longhand's catalogue entry indexes Claude logs, and Devfleet dispatches Claude agents; registering them does not change those behaviours for Codex.

Official Codex references: [MCP setup](https://learn.chatgpt.com/docs/extend/mcp?surface=cli), [skills](https://learn.chatgpt.com/docs/build-skills).

### Desktop and browser control

In the desktop app, install Computer Use from Plugins, enable its server and skill, and grant macOS Screen Recording and Accessibility permissions when prompted. This needs user interaction; the setup script does not grant OS permissions or install the desktop plugin. See [Computer Use](https://learn.chatgpt.com/docs/computer-use).

CLI browser automation can use the `chrome-devtools` or `playwright` MCP entries. These are separate from desktop Computer Use.
