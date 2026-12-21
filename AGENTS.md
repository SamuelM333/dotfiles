# dotfiles

[chezmoi](https://www.chezmoi.io/) source directory for Samuel's machines (Linux and macOS). It lives at `~/.local/share/chezmoi` and is mirrored to the public GitHub repo [SamuelM333/dotfiles](https://github.com/SamuelM333/dotfiles).

## Repo map

| Path | What |
|---|---|
| `dot_*`, `private_*`, `executable_*`, `*.tmpl` | Managed files, named with chezmoi's source-state attributes (`dot_zshrc.tmpl` → `~/.zshrc`) |
| [.chezmoi.toml.tmpl](.chezmoi.toml.tmpl) | Config template, generates the per-machine data (`.pretty_hostname`, …), asked once per machine by `chezmoi init` and kept on later runs. Also sets `bitwarden.unlock = "auto"`, so a run asks for the master password once, not once per item |
| [.chezmoidata/](.chezmoidata) | Static template data |
| [.chezmoidata/xdg.toml](.chezmoidata/xdg.toml) | XDG dirs (`XDG_PROJECTS_DIR`, …) for the whole login session, not just shells: rendered into `environment.d` on Linux and into a LaunchAgent that runs `launchctl setenv` on macOS (`private_Library/LaunchAgents/`, reloaded on change by `run_onchange_after_load-environment-agent.sh.tmpl`) |
| [.chezmoitemplates/](.chezmoitemplates) | Shared template fragments, pulled in with `{{ template "…" . }}` |
| [.chezmoiexternal.toml.tmpl](.chezmoiexternal.toml.tmpl) | Files and repos chezmoi downloads (ghostty shaders and themes, agent skills into `~/.agents/skills`, and on Linux the Godot editor and export templates) |
| [.chezmoidata/godot.toml](.chezmoidata/godot.toml) | Godot version and sha512 checksums (Linux only). The editor lands at `~/.local/bin/godot-<version>` and [dot_local/bin/symlink_godot.tmpl](dot_local/bin/symlink_godot.tmpl) points `~/.local/bin/godot` at it, `dot_local/share/applications/org.godotengine.Godot.desktop.tmpl` launches it with the logo chezmoi downloads into the hicolor icon theme, and `dot_config/environment.d/20-godot.conf` exports that path as `GODOT4_BIN` for godot-rust; export templates go to `~/.local/share/godot/export_templates/<version>.stable`. To upgrade, change the version and both checksums (from the release's `SHA512-SUMS.txt`); the old binary stays on disk until removed by hand |
| [private_dot_claude/](private_dot_claude) | Claude Code (Linux only): `modify_settings.json` merges hooks and defaults into `~/.claude/settings.json`; `skills/` links `~/.claude/skills/<name>` to `~/.agents/skills/<name>`; `rules/` holds global rules, loaded in every project |
| [dot_cursor/rules/](dot_cursor/rules) | Cursor (macOS only): global rules (`~/.cursor/rules/*.mdc`, `alwaysApply: true`). A rule shared with Claude Code keeps its body in `.chezmoitemplates/` and both files include it |
| [.chezmoiscripts/](.chezmoiscripts) | `run_*` scripts chezmoi runs on apply. `run_after_icon-cache.sh` (Linux only) rebuilds `~/.local/share/icons/hicolor/icon-theme.cache` when icons are newer than it, since GNOME Shell skips icons a stale cache doesn't list. `run_onchange_after_node-lts.sh.tmpl` (Linux only) installs the latest Node LTS with Homebrew's `nvm` (versions in `~/.nvm`, loaded by the zshrc) and makes it the default, for npx-based MCP servers. `run_onchange_after_rust-toolchain.sh.tmpl` (Linux only) installs the stable Rust toolchain plus rust-analyzer with Homebrew's keg-only `rustup` (the zshrc puts its `bin` and `~/.cargo/bin` on `PATH`), for Godot GDExtensions in Rust; it reruns once rustup appears after `brew bundle install`. `run_onchange_after_openrazer-daemon.sh.tmpl` (blade15 only) installs the OpenRazer daemon into a venv at `~/.local/share/openrazer/venv` from the release in `.chezmoidata/openrazer.toml`, started by the user unit `dot_config/systemd/user/openrazer-daemon.service`. The kernel modules and udev rules come with the Bazzite image, and layering `openrazer-daemon` would block image updates |
| [.chezmoiignore](.chezmoiignore) | Per-OS and per-host exclusions, and repo files that aren't dotfiles |
| [firefox/user.js](firefox/user.js) | Firefox prefs; `run_after_firefox-user-js.sh.tmpl` copies it into every profile in `profiles.ini` (native and Flatpak). Linux only: macOS denies the terminal access to Firefox's app data |
| [patches/](patches) | Diffs applied to external files by the `run_after` script |

Per-host and per-OS differences go in templates (`.chezmoi.os`, `.chezmoi.hostname`, `.pretty_hostname`) or in `.chezmoiignore`, not in separate branches.

## Local workflow

- Edit the source files here, never the target in `$HOME`. Check with `chezmoi diff` before `chezmoi apply`. A target edited by hand gets overwritten on the next apply; bring such changes back with `chezmoi re-add` or `chezmoi add`.
- Render a template without applying it: `chezmoi execute-template < dot_zshrc.tmpl` or `chezmoi cat ~/.zshrc`.
- A file in the repo root that isn't a dotfile (like this one) must be listed in `.chezmoiignore`, or chezmoi copies it into `$HOME`.
- `.envrc` (direnv) sets the git author and `GH_TOKEN` for the `SamuelM333` account. Run `gh` from inside the repo so it picks them up.

## tmux and AI agents

- [dot_config/tmux/tmux.conf](dot_config/tmux/tmux.conf) is the tmux config. Plugins are git repos cloned by chezmoi into `~/.config/tmux/plugins` (see `.chezmoiexternal.toml.tmpl`) and loaded with `run-shell`; there is no TPM. tmux-resurrect and tmux-continuum save the sessions every 15 minutes and restore them when the server starts; [resurrect-extras](dot_config/tmux/executable_resurrect-extras) carries the `@color` and `@ai_title` window options across, and resumes the agent in each pane with `claude --resume <id>` or `agent --resume <id>`: the agents' session start/end hooks (`just -g agent-state started|ended`) keep the session id and agent in the pane options `@agent_session` and `@agent_cmd`. Claude Code's hooks come from `private_dot_claude/modify_settings.json` (Linux), Cursor CLI's from [dot_cursor/modify_hooks.json](dot_cursor/modify_hooks.json) (macOS).
- `ai [-e] [TITLE] [COLOR]` (zsh alias for `just -g ai`, recipe in [dot_config/just/ai.just](dot_config/just/ai.just)) opens or switches to a tmux window TITLE (default: the current directory's name) with the agent in `$PWD`; `-e`/`--editor` (or `AI_EDITOR=1`) adds `$VISUAL`/`$EDITOR` beside it. The agent is picked with just's `os()`: `claude` on Linux, Cursor's `agent` on macOS (`AI_AGENT` overrides). `prefix a` prompts for the same, editor included. It runs `tmux start-server` first, so when no server is running continuum's restore finishes before it looks for the window; continuum skips that restore while any other tmux server runs, so `ai` runs resurrect's restore itself when the server still has no session.
- Window colors are the `@color` window option, drawn by `window-status-format`; `prefix C` picks one from a palette. `ai` without COLOR gives a new window a random palette color, one not used by another window in the session while any is left; keep its list in `ai.just` in sync with the `prefix C` menu. `prefix A` clears a window's agent status. Agent state is `@agent_state`, set by `just -g agent-state working|waiting|done|clear` from agent hooks; `waiting`/`done` ring the bell and send a desktop notification (OSC 777 through tmux passthrough, so `allow-passthrough all`) unless a focused client is showing that window. On Linux, [private_dot_claude/modify_settings.json](private_dot_claude/modify_settings.json) adds those hooks to `~/.claude/settings.json` without touching the rest of the file, and sets `preferredNotifChannel` to `notifications_disabled`: the hooks are the only notification path, so Claude Code's 60s idle reminder never reaches the desktop, and Claude outside tmux sends none.
- The cheatsheet on `prefix Space` is plain tmux `display-menu` (no plugin, no build step); edit its menus in [dot_config/tmux/which-key.conf](dot_config/tmux/which-key.conf), one `command-alias` per menu. It's a memorization aid: every menu key is the real prefix key for the same action, and each submenu has its own prefix binding (`W` windows, `P` panes, `S` sessions, `C` window color, `R` pane width ratio; the Sessions menu also has resurrect's `C-s` save and `C-r` restore), so a new or changed binding needs the matching menu item. C-h/j/k/l cross between Neovim and tmux panes through vim-tmux-navigator on both sides (NvChad plugin + mappings in `mappings.lua`).

## Public repo

- **Nothing secret goes in a commit.** No tokens, keys, passwords, private hostnames/IPs or work-specific config. Pull secrets in at apply time from a password manager or environment variable through a template, or leave the file out with `.chezmoiignore`.
- **The password manager depends on the OS.** macOS uses Bitwarden (`bitwardenFields` in templates, the `[bitwarden]` section of `.chezmoi.toml.tmpl`); Linux uses Proton Pass (`pass-cli`). Bitwarden changes get the `macos` label, Proton Pass changes `linux`.
- Check the staged diff before every commit (`git diff --cached`).

## Documentation

- `AGENTS.md` describes the repo as it is now and how to work in it. Don't record history, one-off migrations or how a setup was reached; that belongs in commit messages and PRs.

## Git workflow

- **The default branch is `main`.** Ignore the stale `master` branch; branch from the latest `origin/main` (`git fetch origin main && git switch -c <branch> origin/main`).
- **New features always get their own branch and pull request.** Never commit a new feature directly to `main`, and don't pile unrelated features onto an existing feature branch. Push the branch and open a separate PR for it (`gh pr create --base main`).
- **Stage files by name** (`git add dot_zshrc.tmpl .chezmoiignore`). Never use `git add -A`, `git add .` or `git commit -a`: they also pick up local files such as `.claude/` worktrees or scratch output.
- **Don't put `Draft:` or `WIP` in PR titles.** Mark the PR as a draft instead (`gh pr create --draft`, `gh pr ready` when done).
- **Label every new issue.** Pick from the repo's existing labels (`gh label list`), e.g. `bug`, `enhancement`, `documentation`. Don't create new labels without asking.
- **Label every PR by OS.** When opening a PR, and again when later pushes change which files it touches, add `linux` and/or `macos` (`gh pr edit <n> --add-label linux`) from the files it changes. A label means the PR touches config specific to that OS, so it says where to test:
  - `linux`: `private_dot_claude/`, `dot_config/just/claude.just`, `firefox/`, `.chezmoiscripts/*firefox*`, `.chezmoiscripts/*icon-cache*`, `dot_gitconfig`, `dot_config/environment.d/`, `.chezmoidata/godot.toml`, `dot_local/bin/symlink_godot.tmpl`, `dot_local/share/applications/org.godotengine.Godot.desktop.tmpl`, `.chezmoiscripts/*node-lts*`, `.chezmoiscripts/*rust-toolchain*`, and the blade15-only `dot_config/just/blade15.just`, `dot_config/just/scripts/`, `dot_config/scopebuddy/`, `.chezmoiscripts/*openrazer*`, `.chezmoidata/openrazer.toml`, `dot_config/systemd/user/openrazer-daemon.service`.
  - `macos`: `dot_cursor/`, `private_Library/`, `.chezmoitemplates/mac_config.ghostty`.
  - Both: `.chezmoitemplates/` rule bodies shared by Claude and Cursor rules, and files with per-OS branches (`.chezmoiignore`, `dot_zshrc.tmpl`, `dot_config/homebrew/Brewfile.tmpl`) when the change touches both sides or shared lines; label only the side whose branch changed otherwise.
  - Neither: files that apply unchanged on both OSes (nvim, tmux, `ai.just`/`justfile`, zed, VS Code, shared ghostty config, externals, patches).
  - Anything else gated by `.chezmoi.os` in a template or by `.chezmoiignore` gets the label of the OS it applies to.
- **Link issues from the PR.** Put `Closes #N` in the PR description so GitHub closes the issue on merge; mention related issues and PRs by number (`#3`) instead.
- **Tick checklist items as they pass, in PRs and issues.** After testing an item from a PR's or an issue's checklist and it passes, check its box in the description (`- [ ]` → `- [x]`). Tick only what was verified as written: if it passed only in part, or the check itself was wrong, leave it unticked and add a short note on the line. Edit a description with one read and one `gh pr edit <n> --body-file` or `gh issue edit <n> --body-file` per round of checks, not one per item.
  - **Issues also get a comment** with what was tested and the outcome (commands, results, anything that failed or was skipped). A failure goes in that comment too, even when no box changes.
- **GitHub is on the Free plan.** The repo is public, so draft PRs, branch protection and rulesets work. Don't rely on paid features (Team or Enterprise only).
- **Go easy on the API.** `gh` shares a budget of 5,000 REST requests and 5,000 GraphQL points per hour. Get branch state (behind/ahead, heads, diffs) from `git fetch` and local git, not the API. Don't loop over PRs or issues one call each; use one list call (`gh pr list --state open --json number,title,body,headRefName`). Poll checks with `gh pr checks <n> --watch` rather than a tight loop.
- **Keep a PR current with `main` before merging.** Update it on the server with `gh pr update-branch <n> --rebase` (or the PR's **Update branch** button) instead of force-pushing. It uses only what's pushed, so push new commits first.
  - Stacked PRs: update the bottom PR first, then each PR above it. Afterwards check that each branch carries only its own commits (`git log --oneline origin/<base>..origin/<branch>`).
  - After the base PR was squash-merged, merge `main` into the branch instead (`git merge origin/main`, normal push). A rebase would replay the base's old commits and conflict with the squashed copy.
  - A rebase drops merge commits, and with them any conflict fixes made in them. After rebasing a branch that has merge commits, check that those fixes are still in the diff, and redo them as normal commits if not.
  - When a local rebase is unavoidable, restack with `git rebase --fork-point <base> <branch>` and push with `--force-with-lease=<branch>:<expected-sha>`.

## Response style

- **Use the caveman skill by default.** At the start of every session, load the `caveman` skill and follow it for every response until the user says "stop caveman" or "normal mode".
- **Use the caveman skills for their tasks**, without waiting for the slash command:
  - Reviews (a PR, a branch, the diff): `caveman-review`.
  - Getting oriented in the repo, or finding where something lives across files: `caveman-explore`.
  - Questions about the caveman commands: `caveman-help`.
- **Commit messages don't use `caveman-commit`.** It writes Conventional Commits; this repo uses plain imperative subjects (`Drop the caveman-compress skill`).
