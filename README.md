# bootstrap-dev-env

Set up a development machine with one command: the [mise](https://mise.jdx.dev/) tool manager and the CLI tools it installs, shared git settings, a shell prompt and helpers, vim, and a terminal and editor. It is safe to re-run, skips what is already installed and never overwrites your own settings without asking.

| Platform | Status    |
| -------- | --------- |
| macOS    | supported |
| Linux    | planned   |
| Windows  | planned   |

Each platform is one file in [platforms/](platforms/), so adding one does not touch the shared steps. See [platforms/README.md](platforms/README.md).

## Use it

```bash
git clone https://github.com/winmetta/bootstrap-dev-env.git
cd bootstrap-dev-env
./bootstrap.sh              # add --containers to also install docker, colima and lima
```

Open a new terminal afterwards so mise takes effect, then sign in with `gh auth login`, `agy` (Antigravity CLI), `claude` (Claude Code CLI) and `codex` (Codex CLI). Use `az login` when you need Azure; setup does not sign in or create cloud resources.

If a tool fails to install, the script keeps going and lists every failure with a manual fix at the end (exit code 1). Only the platform check, the platform prerequisites and mise stop it, because everything else depends on them. It asks a few questions when it has a terminal (your git name and email, whether git should use Zed or vim, whether to replace a `~/.config/starship.toml` that differs from the shared one). Without a terminal it skips them and prints a note.

## What it does (macOS)

1. Checks the platform and installs the Xcode Command Line Tools (`git`, `curl`, compiler). If it asks you to finish the installer, do that and re-run.
2. Installs mise and activates it in `~/.zshrc` and `~/.bashrc` (and makes `~/.bash_profile` load `~/.bashrc`, because Terminal.app starts bash as a login shell). Adds `~/.local/bin` and mise's shims to `PATH` in `~/.zprofile` (or `$ZDOTDIR/.zprofile`) so editors such as VS Code can find tools when running Git hooks. Respects `MISE_DATA_DIR` for the shims location. Fully quit and reopen the editor after running setup.
3. Installs the CLI tools with mise as global defaults, including AWS CLI (`aws`), Azure CLI (`az`), Google Cloud CLI (`gcloud`), Go, `just`, and GNU Coreutils, sed, grep, Findutils, Gawk, Diffutils, tar, patch, gzip and wget. See [tools/mise-common.txt](tools/mise-common.txt) for shared tools and [tools/mise-macos.txt](tools/mise-macos.txt) for macOS tools (modern `bash`, `tree`). A project can pin another version with its own `mise.toml`. It warns when a copy of a tool outside mise comes first on `PATH`.

   For Azure CLI, it uses Python 3.14 for compatibility with the macOS broker dependency and adds the `bastion` and `ssh` extensions when missing. They enable native Bastion SSH when the Azure Bastion deployment supports it; native client access requires Standard or Premium Bastion with tunneling enabled, which incurs cloud charges. The free Developer SKU uses browser access. Existing installations and extensions are kept, not upgraded.

4. Checks that git has a `user.name` and `user.email`, suggesting your GitHub name and `<id>+<login>@users.noreply.github.com` address (it offers to run `gh auth login` first).
5. Installs shared git settings and aliases from [config/git/dev-env.gitconfig](config/git/dev-env.gitconfig) to `~/.config/git/bootstrap-dev-env.gitconfig`, included at the top of your global git config so your own settings win, and adds the patterns from [config/git/ignore](config/git/ignore) (such as `.DS_Store`) to your global ignore file.
6. Turns on zsh tab completion with zsh's own completion system (no framework): [config/shell/completion.zsh](config/shell/completion.zsh) gives `ls -<Tab>` and `git ch<Tab>` option and command suggestions with descriptions, and the script generates completion files into `~/.config/bootstrap-dev-env/completions/` for the installed tools that can print one (gh, docker, colima, uv, rg, fd, bat, pulumi, mise, ...). Its `source` line is appended to `~/.zshrc` like the others, and it registers zoxide's `z` completion itself, so the order of the lines does not matter. zsh only. Run `explain completion` for the keys.
7. Sets up the starship prompt in your shell startup files and keeps `~/.config/starship.toml` in step with [config/starship/starship.toml](config/starship/starship.toml): copied if you have none; if yours differs, it shows the diff and asks before replacing it (yours is backed up).
8. Hooks `zoxide` and `fzf` into your shell (`z <folder>`, Ctrl-R / Ctrl-T / Alt-C) with options and a long shared history from [config/shell/fzf.sh](config/shell/fzf.sh).
9. Installs the `explain-*` helpers from [config/shell/explain.sh](config/shell/explain.sh) and shell aliases from [config/shell/aliases.sh](config/shell/aliases.sh), under `~/.config/bootstrap-dev-env/`.
10. Installs `histclean` (zsh only) from [config/shell/histclean.zsh](config/shell/histclean.zsh): a function that moves junk entries from your zsh history (commands pasted with their `$` prompt, and lines starting with `:` or `#`) into a review file, so Ctrl-R stays useful. It backs up the history first. Run `histclean -h`, and `histclean -n` to preview.
11. Configures vim: the shared [config/vim/.vimrc](config/vim/.vimrc) is sourced at the top of `~/.vimrc`, and the plugins in `VIM_PLUGINS` (`bootstrap.sh`) are installed as vim packages in `~/.vim/pack/bootstrap-dev-env/start/` (re-running updates them). GitHub Copilot needs a subscription and a one-time `:Copilot setup`; delete `~/.vim/pack/bootstrap-dev-env/start/copilot.vim` to opt out.
12. macOS extras: the JetBrains Mono Nerd Font into `~/Library/Fonts`, [iTerm2](https://iterm2.com/) and [Zed](https://zed.dev/) into `~/Applications` (no admin rights), the `bootstrap-dev-env` iTerm2 profile from [config/macos/iterm/dev-env.json](config/macos/iterm/dev-env.json) as the default, the `zed` command linked into `~/.local/bin`, and the [AWS Session Manager plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html) (`session-manager-plugin` in `~/.local/bin`, which `aws ssm start-session` needs; mise has no package for it). The profile uses **iTerm2 → Settings → Profiles → General → Working Directory → Reuse previous session's directory**. Quit iTerm2 before running the script, because it can overwrite its preferences on quit.
13. Asks whether git should open Zed (`zed --wait`) or vim for commit messages. An editor you already set is kept.
14. Installs this repo's git hooks with `lefthook install` ([lefthook.yml](lefthook.yml)): `shellcheck`, `shfmt`, `markdownlint-cli2`, `prettier --check`, a JSON check, a `gitleaks` secret scan, and a [Conventional Commits](https://www.conventionalcommits.org/) check on the message.
15. With `--containers`: installs `docker`, `docker-compose`, `colima` and `lima` ([tools/mise-containers.txt](tools/mise-containers.txt)) and links `docker-compose` into `~/.docker/cli-plugins`. Prints an architecture-aware Colima startup suggestion, detecting Apple Silicon even in a Rosetta terminal. No engine runs by default, existing profiles are preserved, and the active Docker context is not changed. See the container setup below.
16. Stops macOS from writing `.DS_Store` files on network shares and USB drives (applies after you log out and back in).
17. Installs the VS Code extensions listed in [config/vscode/extensions.txt](config/vscode/extensions.txt).

VS Code and the [Antigravity IDE](https://antigravity.google/download#antigravity-cli) app have no mise package, so install them by hand and re-run the script (the `agy` CLI is installed by mise). On a fresh machine the first run ends with a note that the VS Code CLI was not found. That is expected.

## Container setup on macOS

Run `./bootstrap.sh --containers` to install the tools, then inspect `colima version`, `colima start --help` and `colima list`. The bootstrap prints a suggested command for a new profile; it does not run it or edit Colima configuration. Check for a supported macOS version (VZ and Rosetta require macOS 13 or newer), and choose an unused profile name instead of `dev` if needed:

```bash
# Apple Silicon: native ARM64 VM, with Rosetta available for AMD64 Linux processes.
colima start dev --runtime docker --arch aarch64 --vm-type vz --vz-rosetta --activate=false

# Intel Mac: native x86_64 VM; Rosetta is not used.
colima start dev --runtime docker --arch x86_64 --vm-type vz --activate=false
```

Use the command for your hardware, not both. Prefer native ARM64 images on Apple Silicon. Select `--platform linux/amd64` per container only when needed; enabling Rosetta does not make all containers AMD64. A full `x86_64` QEMU VM on Apple Silicon is a slower alternative for workloads that need an x86 guest/kernel, not the general default. See [Lima's multi-architecture guide](https://lima-vm.io/docs/config/multi-arch/) and [Colima's documentation](https://github.com/abiosoft/colima).

Existing profiles need inspection before changes: creation flags do not migrate their architecture, VM type or runtime. Do not delete or recreate a profile just to apply these suggestions. `--activate=false` preserves the active Docker context. Discover and inspect the new profile's context with `docker context ls` and `docker context inspect CONTEXT`, then use `docker --context CONTEXT info` to verify readiness. Use `docker --context CONTEXT ...` for subsequent commands. If you deliberately want Colima to be your active context for future Docker commands, run `docker context use CONTEXT` after verifying its endpoint and any `DOCKER_HOST` or `DOCKER_CONTEXT` overrides.

This generic bootstrap does not install project-selected agent skills. A workspace bootstrap can separately install the Colima skill for Antigravity, Codex, and Claude Code; that does not configure a VM or select a Docker context.

## Optional AWS skills for Antigravity, Codex and Claude Code

The bootstrap installs AWS CLI through mise. It does not sign in to AWS or install agent skills. After the bootstrap, use [scripts/setup-aws-skills.sh](scripts/setup-aws-skills.sh) to install only the skills you choose from the official [Agent Toolkit for AWS catalog](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/aws-cli.html). It targets the shared **Universal** skills directory (`~/.agents/skills/`, used by both Antigravity and Codex) and Claude Code's skills directory explicitly.

First select a named profile and authenticate. For an existing IAM Identity Center profile:

```bash
export AWS_PROFILE=example-dev
mise exec -- aws sso login --profile "$AWS_PROFILE"
mise exec -- aws sts get-caller-identity --profile "$AWS_PROFILE"
```

If the SSO profile does not exist, configure it first with `mise exec -- aws configure sso --profile example-dev`. If you use AWS console-based sign-in instead of IAM Identity Center, use `mise exec -- aws login --profile "$AWS_PROFILE"` in place of `sso login`. Logging in to a named profile does not select it for subsequent commands; keep `AWS_PROFILE` set or pass `--profile` on every call. Existing credential environment variables can override profile credentials, so confirm the returned account and identity before continuing.

Select a small subset, for example:

```bash
bash scripts/setup-aws-skills.sh aws-iam aws-serverless
```

These nine skills are examples, not a required bundle:

| Skill                             | Use                                                     |
| --------------------------------- | ------------------------------------------------------- |
| `aws-billing-and-cost-management` | Costs, budgets and optimization                         |
| `aws-compute`                     | EC2 and fleet operations                                |
| `aws-iam`                         | IAM roles, policies and common pitfalls                 |
| `aws-networking`                  | Routing to networking and traffic-protection procedures |
| `aws-security`                    | Security service configuration and findings             |
| `aws-serverless`                  | Lambda, APIs and event-driven service selection         |
| `aws-well-architected-review`     | Workload architecture reviews                           |
| `launch-with-aws`                 | Application migration with AWS Blocks                   |
| `signing-in-to-aws`               | Local AWS authentication guidance                       |

To select all nine, name them explicitly:

```bash
bash scripts/setup-aws-skills.sh \
  aws-billing-and-cost-management aws-compute aws-iam aws-networking \
  aws-security aws-serverless aws-well-architected-review \
  launch-with-aws signing-in-to-aws
```

The script uses the mise-managed CLI, checks for toolkit support, and installs the latest catalog version of each missing skill. It preserves existing skill directories and their versions, including manually installed skills; it reports an incomplete directory instead of overwriting it. For Claude Code, it honors an existing `CLAUDE_CONFIG_DIR` directory (including `~` and `~/` prefixes); an unset, empty or nonexistent override falls back to `~/.claude`, matching AWS CLI behavior. Failures are reported while the remaining installations are attempted; rerun the same command to retry missing copies. Catalog requests use `us-east-1`, independently of your workload Region. No cloud resources, MCP configuration, credentials or project rules are changed by this script. Restart the agents after installation.

Inspect installations and check for available updates separately:

```bash
mise exec -- aws agent-toolkit list-installed-skills --agent universal
mise exec -- aws agent-toolkit list-installed-skills --agent claude-code
mise exec -- aws agent-toolkit check-skill-updates --all --region us-east-1
```

To deliberately update one skill in both agents:

```bash
mise exec -- aws agent-toolkit update-skill --skill-name aws-serverless --agent universal --region us-east-1
mise exec -- aws agent-toolkit update-skill --skill-name aws-serverless --agent claude-code --region us-east-1
```

To remove an unwanted skill, for example `launch-with-aws`, remove only that skill from each agent:

```bash
mise exec -- aws agent-toolkit remove-skill --skill-name launch-with-aws --agent universal
mise exec -- aws agent-toolkit remove-skill --skill-name launch-with-aws --agent claude-code
```

Removal deletes the selected local skill files. Leave that skill out of future setup commands to keep it absent. Restart the agents after updates or removals. AWS CLI manages these skills separately from skills installed through `npx skills`; use the same installation mechanism for future maintenance.

## Learn the tools you just installed

Open a new terminal, then:

```text
explain                  list every explain-* command with a one-line description
explain <name>           the same as explain-<name>: explain rg, explain git aliases
explain <tool> -x        only the lines about one option: explain rg -w
explain-tools            each tool the script installs: what it is and an example
explain-mise             what mise is, plus the everyday commands
explain-aliases          shell aliases such as ll, la and tree2
explain-git-aliases      git aliases with what they do
explain-git-config       the shared git settings with their current values
explain-command <cmd>    where a command comes from, and every copy on your PATH
explain-<tool>           a cheat sheet for one tool (explain-rg, explain-jq, ...)
```

Cheat sheets are one text file per tool in [config/shell/cheatsheets/](config/shell/cheatsheets/). To add one, drop a `<tool>.txt` file there and re-run the script.

The `prs` shell alias lists open pull requests in the current repository with their number, title, branch and full URL on its own line so terminals can make it clickable. It accepts `gh pr list` flags, for example `prs --state all`, `prs --author @me` or `prs -R <owner>/<repo>`. Run `explain aliases` to see its definition.

The GNU command catalog in [config/shell/gnu-tools.txt](config/shell/gnu-tools.txt) adds `explain <command>` and `explain-<command>` for every command in these GNU packages, including companion commands such as `sha256sum`, `updatedb`, `diff3` and `zgrep`. Each entry describes the command, shows an example and points to its GNU manual; a longer cheat sheet takes precedence when one exists. `explain coreutils`, `explain findutils` and `explain diffutils` describe the packages. Help includes upstream commands that are unavailable in some builds (for example SELinux tools on macOS), and marks deprecated wrappers such as `egrep`.

### GNU tools and command lookup

After installing or finding an existing GNU package, the bootstrap checks its main commands through `mise exec -- <command> --version`, including companion commands such as `awk`, `xargs`, `stat` and `date`. Missing commands and non-GNU implementations are recorded as failures in the final summary, even when package installation succeeds. These checks do not depend on the current shell having activated mise.

The explicit `conda:<package>` entries select the GNU projects from conda-forge, including **GNU Coreutils, not uutils** (mise's plain `coreutils` entry selects uutils). Packages expose their normal command names, including `awk` and `gawk`. They install under mise's data directory and do not replace system binaries. Native macOS utilities remain available by absolute path, such as `/usr/bin/sed`.

Open a new terminal to activate mise, or use `mise exec -- <command>` in scripts and noninteractive shells. For example:

```bash
mise exec -- ls --version
mise exec -- sed --version
mise exec -- awk --version
mise exec -- xargs --version
explain command sed             # inspect every copy on PATH
```

Aliases, shell functions and builtins can still take precedence over PATH. For builtins such as `echo`, `printf`, `pwd`, `test` and `[`, use `mise exec -- env <command>` when you specifically need the external GNU implementation. The bootstrap's initial setup continues to support native macOS tools and Bash 3.2 so it can install GNU tools on a fresh machine. OS-specific steps stay in the platform files; Linux support is still planned.

## Where it changes your machine

Everything the script writes, so you can review or undo it. Files it owns are replaced on every run; files you own only get a line added (never removed), and are never overwritten without asking.

**Files the script owns** (replaced on every run; edit the source in this repo instead):

| Path                                                                                  | What                                                                                                     | Source                                                             |
| ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| `~/.config/bootstrap-dev-env/completion.zsh`                                          | zsh tab completion settings                                                                              | [config/shell/completion.zsh](config/shell/completion.zsh)         |
| `~/.config/bootstrap-dev-env/completions/_<tool>`                                     | completion scripts generated from the installed tools (gh, docker, uv, rg, ...); regenerated on each run | generated by `bootstrap.sh` (`COMPLETION_GENERATORS`)              |
| `~/.cache/zsh/zcompdump*`, `~/.cache/zsh/zcompcache/`                                 | zsh's completion cache; the dump is deleted and rebuilt when a completion file changes                   | created by zsh                                                     |
| `~/.config/bootstrap-dev-env/aliases.sh`                                              | shell aliases                                                                                            | [config/shell/aliases.sh](config/shell/aliases.sh)                 |
| `~/.config/bootstrap-dev-env/histclean.zsh`                                           | `histclean` function (zsh history cleanup)                                                               | [config/shell/histclean.zsh](config/shell/histclean.zsh)           |
| `~/.config/bootstrap-dev-env/explain.sh`                                              | `explain-*` helpers                                                                                      | [config/shell/explain.sh](config/shell/explain.sh)                 |
| `~/.config/bootstrap-dev-env/gnu-tools.txt`                                           | GNU command descriptions and examples used by `explain` and `explain-tools`                              | [config/shell/gnu-tools.txt](config/shell/gnu-tools.txt)           |
| `~/.config/bootstrap-dev-env/cheatsheets/*.txt`                                       | one cheat sheet per tool (sheets removed from the repo stay until you delete them)                       | [config/shell/cheatsheets/](config/shell/cheatsheets/)             |
| `~/.config/bootstrap-dev-env/fzf.sh`                                                  | fzf options and shell history settings                                                                   | [config/shell/fzf.sh](config/shell/fzf.sh)                         |
| `~/.config/bootstrap-dev-env/.vimrc`                                                  | shared vimrc                                                                                             | [config/vim/.vimrc](config/vim/.vimrc)                             |
| `~/.config/git/bootstrap-dev-env.gitconfig`                                           | shared git settings and aliases                                                                          | [config/git/dev-env.gitconfig](config/git/dev-env.gitconfig)       |
| `~/.vim/pack/bootstrap-dev-env/start/`                                                | vim plugins, cloned from GitHub and updated on each run                                                  | `VIM_PLUGINS` in [bootstrap.sh](bootstrap.sh)                      |
| `~/Library/Application Support/iTerm2/DynamicProfiles/bootstrap-dev-env.json` (macOS) | iTerm2 profile                                                                                           | [config/macos/iterm/dev-env.json](config/macos/iterm/dev-env.json) |

**Files you own** (the script appends a line, or asks first):

| Path                                                                             | Change                                                                                                                                                                                                                                                                          |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `~/.zshrc` (or `$ZDOTDIR/.zshrc`) and `~/.bashrc`                                | appended once each: mise activation, starship, zoxide, fzf, and a `source` of `fzf.sh`, `explain.sh` and `aliases.sh`; in `~/.zshrc` only, a `source` of `completion.zsh` and `histclean.zsh`                                                                                   |
| `~/.bash_profile`                                                                | made to load `~/.bashrc` (created, or one line appended). If `~/.bash_login` or `~/.profile` is in use instead, it prints a note and leaves your files alone                                                                                                                    |
| `~/.zprofile` (or `$ZDOTDIR/.zprofile`)                                          | appended once: adds `~/.local/bin` and `${MISE_DATA_DIR:-$HOME/.local/share/mise}/shims` to `PATH` for login shells and editor Git hooks                                                                                                                                        |
| `~/.gitconfig` (or `~/.config/git/config` if it exists, or `$GIT_CONFIG_GLOBAL`) | an `[include]` of the shared gitconfig added at the top, so your own settings win; `user.name`, `user.email` and `core.editor` set only if missing                                                                                                                              |
| `~/.config/git/ignore` (or the file `core.excludesFile` points to)               | lines from [config/git/ignore](config/git/ignore) added if missing                                                                                                                                                                                                              |
| `~/.vimrc`                                                                       | `source ~/.config/bootstrap-dev-env/.vimrc` added at the top                                                                                                                                                                                                                    |
| `~/.config/starship.toml` (or `$STARSHIP_CONFIG`)                                | copied if missing; if it differs, the script shows the diff and asks, and backs yours up to `starship.toml.bak-<date>` before replacing it                                                                                                                                      |
| `~/.config/mise/config.toml`                                                     | tools added by `mise use -g`                                                                                                                                                                                                                                                    |
| `~/.gemini/config/config.json`                                                   | `userSettings.globalPermissionGrants.allow` entries (expanded absolute `read_file(...)` paths for `~/.config/git`, `${MISE_DATA_DIR:-~/.local/share/mise}`, `~/.agents/skills` and `~/.gemini/config/skills`, plus `command(...)` rules for skill scripts and `gh pr` commands) |

**Installed software:**

| Path                                                                                    | What                                                                                |
| --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `~/.local/bin/mise`                                                                     | mise itself (its installer); the tools it installs live under `~/.local/share/mise` |
| `~/.local/bin/zed` (macOS)                                                              | link to the `zed` command inside `Zed.app`                                          |
| `~/.local/bin/session-manager-plugin` (macOS)                                           | the AWS Session Manager plugin binary, when missing                                 |
| `${AZURE_EXTENSION_DIR:-${AZURE_CONFIG_DIR:-~/.azure}/cliextensions}/bastion` and `ssh` | Azure CLI extensions installed when missing; existing extensions are preserved      |
| `${CLOUDSDK_CONFIG:-~/.config/gcloud}`                                                  | Google Cloud CLI may initialize local settings and logs during installation         |
| `~/Applications/iTerm.app`, `~/Applications/Zed.app` (macOS)                            | installed when missing from `/Applications` and `~/Applications`                    |
| `~/Library/Fonts/JetBrainsMonoNerdFont*.ttf` (macOS)                                    | the Nerd Font, when missing                                                         |
| `~/.docker/cli-plugins/docker-compose`                                                  | link to mise's `docker-compose`, only with `--containers`                           |
| `.git/hooks/` of this repo                                                              | hooks written by `lefthook install`                                                 |

**Optional AWS skills setup only** (`bash scripts/setup-aws-skills.sh <skill-name>...`): creates `~/.agents/skills/` and `~/.claude/skills/` (or `<CLAUDE_CONFIG_DIR>/skills/` when the expanded override directory already exists) if missing, then writes selected missing skills beneath them as `<skill-name>/` (including `SKILL.md`, `.aws-skill-metadata` and any bundled references, scripts or assets). Existing skill directories are preserved. These paths are not written by `bootstrap.sh`. The separate update and removal commands above replace or delete only the selected skill's files.

**Settings written with `defaults` (macOS):** `com.apple.desktopservices` `DSDontWriteNetworkStores` and `DSDontWriteUSBStores` (both true), and `com.googlecode.iterm2` `Default Bookmark Guid` (the profile above becomes the iTerm2 default).

**To undo it:** delete the files in the first table, remove the lines mentioning `bootstrap-dev-env` and the mise, starship, zoxide and fzf lines from your startup files, remove the `[include]` from your git config, and remove the `source` line from `~/.vimrc`.

## Change it

- **Add a tool:** add a `tool:command` line to [tools/mise-common.txt](tools/mise-common.txt) (or a platform list), add a line to `_explain_tools_data` in [config/shell/explain.sh](config/shell/explain.sh), and optionally a cheat sheet.
- **GNU command help:** update [config/shell/gnu-tools.txt](config/shell/gnu-tools.txt) (`package|command|description|example`); use a dedicated cheat sheet for a longer explanation. Examples are displayed as text and never executed. Run `bash scripts/test-gnu-tools.sh` to check coverage and help dispatch.
- **GNU verification:** `bash scripts/test-gnu-verification.sh` tests successful and missing commands, BSD/uutils fallbacks and re-runs without installing anything. Run it with `/bin/bash` on macOS to cover Bash 3.2.
- **AWS skills setup:** `bash scripts/test-aws-skills.sh` checks selective installation, preservation and failure handling with mocked AWS calls; it does not access AWS or installed skills.
- **Colima startup suggestions:** `bash scripts/test-colima-guidance.sh` checks Apple Silicon, Intel, Rosetta terminals and unsupported/unknown platforms using mocked system probes. It does not start a VM or change Docker contexts.
- **Add a platform:** see [platforms/README.md](platforms/README.md).
- The scripts run on the bash 3.2 that ships with macOS: no associative arrays, `mapfile`, `${var,,}` or other bash 4+ features. `lefthook` checks `shellcheck -s bash` and `shfmt`.

CI ([.github/workflows/ci.yml](.github/workflows/ci.yml), job `checks`) runs the same checks on every pull request. The default-branch rules are in [rulesets/default.json](rulesets/default.json).

## Manual install

To install only Go with an existing mise installation, run `mise use -g go`, then check it with `go version`.

To install only the task runner with an existing mise installation, run `mise use -g just`. In a project with a `justfile`, use `just --list` to list its recipes and `just <recipe>` to run one.

Without the script, on macOS: install the Command Line Tools (`xcode-select --install`), mise (`curl -fsSL https://mise.run | sh`, then add `eval "$(~/.local/bin/mise activate zsh)"` to `~/.zshrc`), then `mise use -g <tool>` for each tool in the lists in [tools/](tools/). Copy the files from [config/](config/) to where `bootstrap.sh` puts them (the `*_DEST` variables at the top of it) and source them from `~/.zshrc`. For VS Code extensions, run `code --install-extension <id>` for each id in [config/vscode/extensions.txt](config/vscode/extensions.txt).
