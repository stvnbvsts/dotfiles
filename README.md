# dotfiles

My personal [chezmoi](https://www.chezmoi.io/) repo: dotfiles and machine setup, kept in sync across machines.

## Contents

- `dot_config/btop/btop.conf` → `~/.config/btop/btop.conf`
- `dot_config/ghostty/config.ghostty` → `~/.config/ghostty/config.ghostty`
- `dot_config/zed/private_settings.json` → `~/.config/zed/settings.json` (perms `600`)
- `dot_config/zellij/config.kdl` → `~/.config/zellij/config.kdl`
- `dot_zshrc.tmpl` → `~/.zshrc`

## 1. Bootstrap a new machine

Install chezmoi and apply this repo's dotfiles in one step. When prompted, type `w` for `work` or `p` for `personal`.

```sh
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b "$TMPDIR" init --apply --no-pager stvnbvsts; rm -f "$TMPDIR/chezmoi"
```

This:
1. Downloads a temporary `chezmoi` binary into `$TMPDIR` (not on `PATH`), then deletes it when the command finishes, even if setup fails. If it fails, rerun the same command.
2. Clones this repo into `~/.local/share/chezmoi` (the *source directory*).
3. Applies it: installs Homebrew and the Brewfile packages, including `chezmoi` itself, then writes the managed files into your home directory (the *destination directory*, usually `~`).

Open a new terminal afterwards. The new shell picks up Homebrew's `PATH`, so `chezmoi` works from then on.

If chezmoi is already installed on a new machine, you can preview the changes before applying them.

```sh
chezmoi init stvnbvsts   # clone the repo and choose a profile
chezmoi diff             # review what would change
chezmoi apply            # install packages and write the files
```

Using `git@github.com:...` instead of the GitHub username also works if you prefer SSH.

### Migrate an existing laptop

On each laptop, keep the existing chezmoi installation and checkout. Before pulling the profile changes, run `chezmoi diff` and save any local edits you want to keep. Once the changes are in the shared repo, pull them without applying.

```sh
chezmoi update --apply=false
```

Run `chezmoi init` and type `w` on your work laptop or `p` on your personal laptop. If you already maintain a custom local chezmoi config, use `chezmoi edit-config` instead and add `profile = "work"` or `profile = "personal"` under `[data]` in TOML. Reuse the existing `[data]` section if there is one. In YAML or JSON, set the equivalent `data.profile` value.

Preview the changes, then apply them once you're happy with the diff.

```sh
chezmoi diff
chezmoi apply
```

### Check or change the saved profile

```sh
chezmoi execute-template '{{ get . "profile" | default "(unset)" | println }}'
```

This prints `work`, `personal`, or `(unset)` if the laptop has no saved profile. Plain `chezmoi init` reuses a saved profile. At the interactive prompt, chezmoi accepts a choice as soon as the typed prefix is unique. For example, if the choices were `work` and `weekend`, type `wo` for `work` or `we` for `weekend`.

To set the work profile directly with the repo's generated config, run the following. For a personal laptop, replace `=work` with `=personal`.

```sh
chezmoi init --prompt --promptChoice 'Laptop profile (w for work or p for personal)=work'
```

For a custom local config, use `chezmoi edit-config` to change the profile and preserve your other settings. After changing profiles, review `chezmoi diff` before applying. Previously installed apps stay installed.

### Package installation

[`packages/Brewfile`](packages/Brewfile) lists shared apps. [`packages/Brewfile.work`](packages/Brewfile.work) and [`packages/Brewfile.personal`](packages/Brewfile.personal) add apps for the selected profile.

`run_onchange_before_install-packages.sh.tmpl` installs Homebrew if missing, adds Homebrew's `PATH` setup to `~/.zprofile` if missing (other lines in that file are left alone), runs `brew bundle --no-upgrade` for the shared Brewfile and the selected profile's Brewfile, installs Oh My Zsh if missing, and selects Homebrew's zsh as the login shell. It runs before writing dotfiles when the script, shared Brewfile, or active profile's Brewfile changes. Cask installation and login-shell setup can request your macOS administrator password.

### Password prompt stuck at “Waiting for data…”

“Waiting for data... (^X or interrupt to abort)” is a message from the `less` pager. If it appears alongside `Password:`, the pager and an installer or `sudo` prompt may be competing for terminal input. Oh My Zsh defaults `PAGER` to `less`, so changing terminal apps does not necessarily avoid it. This repo's chezmoi config sets `pager = ""`, so this should only happen on a laptop whose config predates that setting (run `chezmoi init` to regenerate it) or on the very first bootstrap if `--no-pager` is left out.

Stop the stuck invocation with Ctrl-C (if still in `less`, press `q` to exit it), then run these commands separately in the same terminal:

```sh
sudo -v
chezmoi apply --no-pager -v
```

Password entry normally shows no characters. `--no-pager` leaves interactive authentication enabled while disabling the pager. Do not run chezmoi itself with `sudo`. If this still stalls, note the last installation step printed by the verbose command. Chezmoi's upstream tracker also documents a [pager/prompt deadlock](https://github.com/twpayne/chezmoi/issues/4874).

## 2. Chezmoi handbook

The core idea: this repo (the **source directory**, `~/.local/share/chezmoi`) holds *representations* of files that get rendered into your **home directory** (the **destination**). You never edit `~/.config/ghostty/config.ghostty` directly and hope it matches the repo — you go through chezmoi so both stay in sync.

### The two directories

| | Path | What it is |
|---|---|---|
| Source | `~/.local/share/chezmoi` | This git repo. File names are prefixed/encoded (`dot_config` → `.config`). |
| Destination | `~` (your home dir) | The real files chezmoi manages. |

### Daily workflow

The golden rule: **edit through chezmoi, never edit the destination file directly and forget to sync it back.**

```sh
chezmoi edit ~/.config/ghostty/config.ghostty  # opens the source file in $EDITOR
chezmoi diff                            # preview what would change on disk
chezmoi apply                           # install packages and write changes
```

If you *did* edit the real file directly (e.g. `~/.config/ghostty/config.ghostty`) and want to pull that change back into the repo:

```sh
chezmoi re-add                # or: chezmoi add ~/.config/ghostty/config.ghostty
```

For templated files such as `~/.zshrc`, use `chezmoi edit` to update the source template.

Other everyday commands:

```sh
chezmoi cd                    # drop into a subshell inside the source dir (plain `cd`/git work here)
chezmoi status                # what's changed, source vs. destination
chezmoi diff                  # full diff of pending changes
chezmoi apply -v              # apply, verbosely, with interactive prompts
chezmoi apply --dry-run -v    # see what *would* happen without writing anything
chezmoi update                # git pull + apply — pick up changes made elsewhere
```

### Adding a new file to be managed

```sh
chezmoi add ~/.gitconfig
```

This copies `~/.gitconfig` into the source directory as `dot_gitconfig`. Commit it like any other file.

```sh
chezmoi cd
git add dot_gitconfig
git commit -m "Add Git config"
git push
```

### Naming conventions (source ↔ target)

chezmoi encodes attributes in the filename so it doesn't need extra config for common cases:

| Source name | Destination |
|---|---|
| `dot_gitconfig` | `~/.gitconfig` |
| `dot_config/nvim/init.vim` | `~/.config/nvim/init.vim` |
| `private_dot_ssh/config` | `~/.ssh/config` (perms `600`) |
| `executable_bin_script` | `~/bin/script`, marked `+x` |
| `run_once_install.sh` | script run once, never again (unless removed from state) |
| `run_onchange_install.sh.tmpl` | script re-run whenever its rendered content changes |
| `symlink_dot_something` | creates a symlink instead of a regular file |

Full reference: `chezmoi source-path` / [chezmoi attributes docs](https://www.chezmoi.io/reference/target-types/).

### Templating (per-machine differences)

Any file suffixed `.tmpl` is run through Go templates before being written. Useful for work vs. personal machine differences, e.g. in `dot_gitconfig.tmpl`:

```
[user]
    email = {{ .email }}
```

Values like `.email` come from `~/.local/share/chezmoi/.chezmoi.toml.tmpl` (prompted on `chezmoi init`, or set as static data). Built-in variables like `{{ .chezmoi.os }}` and `{{ .chezmoi.hostname }}` let a single file branch per-machine:

```
{{ if eq .chezmoi.os "darwin" }}
# macOS-only config
{{ end }}
```

### Secrets

Never commit secrets in plaintext. chezmoi integrates with password managers/secret stores (1Password, Bitwarden, pass, macOS Keychain, etc.) via template functions, e.g.:

```
token = {{ (onepasswordRead "op://Personal/GitHub/token") }}
```

The secret is fetched at `apply` time and never stored in the repo.

### Scripts (`run_` files)

Scripts live alongside dotfiles in the source dir and run as part of `chezmoi apply`:

- `run_once_*` — runs exactly once per machine (tracked in chezmoi's internal state).
- `run_onchange_*` — reruns whenever the script's own content (or templated content) changes; this is the mechanism for "install packages when my package list changes."
- Prefix with `before_`/`after_` to control ordering relative to file writes, e.g. `run_before_...` / `run_after_...`.

This is where package installation (Homebrew bundle, Ansible, etc.) or macOS defaults (`defaults write ...`) belong once added.

### Useful cheatsheet

```sh
chezmoi init <repo>            # clone + set up, no apply
chezmoi init --apply <repo>    # clone + apply in one go
chezmoi edit <file>            # edit source file for a managed target
chezmoi add <file>             # start managing a new file
chezmoi re-add                 # pull manual edits back into source
chezmoi diff                   # preview pending changes
chezmoi apply                  # write pending changes to disk
chezmoi update                 # git pull + apply (sync from remote)
chezmoi cd                     # shell into the source dir
chezmoi doctor                 # sanity-check your setup
chezmoi managed                # list all managed files
chezmoi unmanaged               # list files chezmoi is NOT tracking (useful for finding what to `add`)
```
