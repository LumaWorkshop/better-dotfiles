# better-dotfiles

![Better Dotfiles](assets/brand/better-dotfiles-intro.png)

> Setup EVERYTHING with a single command.

## How this works

[Chezmoi](https://chezmoi.io):
- Gather one-time input data from the user
- Install package manager and setup ansible
- Install dotfiles - including global scripts, [cheatsheets](docs/cheatsheet-guide.md), and more

[Ansible](https://github.com/ansible/ansible):
- Run on first init or if applicable ansible files change
- Install packages, applications, fonts, system configuration (managed outside dotfiles), and more

Supports Debian, Fedora, MacOS, and Windows (`wsl`).

## Philosophy

Heavy customization of tools and environments can feel efficient, but it tends to slow things down on shared or unfamiliar machines.
These dotfiles aim for minimal customization across all tooling.
Containers are preferred over local installs to keep environments predictable, reproducible, and controlled.


## Quick start

Optionally use a [package manager](https://www.chezmoi.io/install) **(recommended)** or install  `chezmoi` natively (see Useful Commands).

Apply dotfiles and run applicable ansible playbooks.
```bash
export GITHUB_USERNAME=lumaworkshop
sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply $GITHUB_USERNAME
```
> For macOS, installs `brew` if missing. For Windows, installs `winget`.


## Playbook run scenarios

See [dot_bootstrap/](/dot_bootstrap/) for the various playbooks that may automatically run. 
The ansible installer will run once on init, and the playbooks will run both on init and whenever they are modified.

| Scenario | `run_once_*.sh` | `run_onchange_*.sh.tmpl` |
|----------|-----------------|--------------------------|
| Fresh machine (`init --apply`) | Runs (never ran before) | Runs (hash not in state) |
| Re-apply, playbook unchanged | Skipped | Skipped |
| Re-apply, playbook edited | Skipped | Runs (hash changed) |

> Important Pitfall: `install_ansible` needs to remain alphabetically ahead of `provision` runner.


## Useful commands

Run `cheatsheet chezmoi` to print useful commands in the terminal.

```bash
# Install chezmoi without package manager
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b ~/.local/bin

# Manually make changes and commits from here
cd ~/.local/share/chezmoi

# Recommended init approach - clones the repo into ~/.local/share/chezmoi/
chezmoi init --apply $GITHUB_USERNAME

# (Optional) Init for non-standard local path - then add sourceDir to the generated chezmoi.toml config
chezmoi init --apply --source /local/path/to/dotfiles

# See what changes would be made
chezmoi diff

# Apply source → home dir 
chezmoi apply <OPTIONAL_PATH>

# Apply without ansible provisioning
chezmoi apply --exclude=scripts  # skips both run_once_* and run_onchange_*
chezmoi apply --exclude=run_onchange # only allow run_once scripts to execute

# Copy home dir edits → source
chezmoi re-add <OPTIONAL_PATH>

# Edit a managed file in place (opens in $EDITOR, applies on save)
chezmoi edit ~/.bashrc

# View the current chezmoi state
chezmoi state dump

# Re-run a run_once script after changes
chezmoi state delete-bucket --bucket=scriptState && chezmoi apply

# Run Ansible playbook manually
ansible-playbook ~/.bootstrap/provision-workstation-macos.yml --ask-become-pass  # macOS
ansible-playbook ~/.bootstrap/provision-workstation-linux.yml --ask-become-pass  # Linux

# List available cheatsheets
cheatsheet
```
