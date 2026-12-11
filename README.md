# facet

**One command to set up any machine. Every time.**

facet is a developer environment manager that keeps your dotfiles, packages, and configs in sync across every machine you touch. Describe your setup once in YAML, switch between profiles instantly — work laptop, personal desktop, CI runner, whatever.

No more "let me spend an afternoon setting up my new laptop." No more "which machine has my latest .zshrc?" No more brittle install scripts that break after six months.

```sh
facet apply work    # packages installed, configs deployed, done
```

## Why facet?

**Existing tools solve pieces of the puzzle.** GNU Stow symlinks dotfiles but doesn't install packages. Homebrew Bundle installs packages but doesn't manage configs. Chezmoi manages dotfiles but has its own templating language to learn.

**facet solves the whole thing:**

| Feature | Stow | chezmoi | Homebrew Bundle | **facet** |
|---------|------|---------|-----------------|-----------|
| Dotfile deployment | ✅ | ✅ | — | ✅ |
| Template variables | — | ✅ (Go templates) | — | ✅ (simple `${facet:var}`) |
| Package installation | — | — | ✅ (macOS only) | ✅ (any OS) |
| Per-machine profiles | — | partial | — | ✅ |
| Profile switching | — | — | — | ✅ |
| Secret management | — | partial | — | ✅ (`.local.yaml`) |
| Single config format | ✅ | ❌ (Go templates) | ✅ | ✅ (plain YAML) |

**It's just YAML.** No DSL to learn. No Go template syntax. No scripting language. Write what you want, apply it.

## Quick Start

```sh
# Install
go install facet@latest

# Scaffold a new config repo
mkdir ~/dotfiles && cd ~/dotfiles
facet scaffold

# Edit base.yaml — your shared foundation
# Create profiles/work.yaml — your work machine
# Drop config files in configs/

# Apply it
facet apply work

# Check what's deployed
facet status
```

## How It Works

### Three layers, one merge

```
resolved base from extends →  shared packages, configs, vars
  + profiles/work.yaml     →  work-specific additions & overrides
  + ~/.facet/.local.yaml   →  machine secrets (never committed)
  ─────────────────────────
  = your fully resolved environment
```

Each layer can define **packages**, **configs**, and **variables**. Layers merge predictably: maps merge deeply, packages union by name (overlay wins on conflict), configs shallow-merge (same target → overlay wins).

### Your config repo

```
~/dotfiles/
├── facet.yaml                 # marker (facet finds your repo by this)
├── base.yaml                  # shared foundation
├── profiles/
│   ├── work.yaml              # extends: ./base.yaml
│   └── personal.yaml          # extends: git@github.com:me/dotfiles.git@main
├── configs/
│   ├── .zshrc                 # shared dotfile → symlinked
│   ├── .gitconfig             # has ${facet:...} → templated
│   └── work/
│       ├── .gitconfig         # work-specific override
│       └── .npmrc
```

```
~/.facet/                      # machine-local, never committed
├── .local.yaml                # secrets & per-machine vars
└── .state.json                # tracks what's applied
```

## Profiles

Each profile points `extends` at a base locator. Supported forms include:

- `base.yaml`
- `shared/base.yaml`
- `./shared-config`
- `https://github.com/me/personal-dotfiles.git`
- `https://github.com/me/personal-dotfiles.git@main`
- `git@github.com:me/personal-dotfiles.git@v1.2.0`

Merge order is:

1. resolved base from `extends`
2. selected profile
3. `~/.facet/.local.yaml`

When the base comes from git, facet clones it fresh for each `apply` and removes the clone after the run. Configs inherited from that git base are materialized into place instead of symlinked so they keep working after cleanup.

```yaml
# profiles/work.yaml
extends: ./base.yaml

vars:
  git:
    email: you@company.com
    signingkey: ABC123

packages:
  - name: docker
    install: brew install docker
  - name: node
    install: brew install node

configs:
  ~/.gitconfig: configs/work/.gitconfig
  ~/.npmrc: configs/work/.npmrc
```

## Variables

Use `${facet:var.name}` in config files and install commands. Variables resolve from the merged layer stack.

```yaml
# base.yaml
vars:
  git:
    name: Your Name
  editor: nvim
```

```
# configs/.gitconfig — facet auto-detects this needs templating
[user]
    name = ${facet:git.name}
    email = ${facet:git.email}
[core]
    editor = ${facet:editor}
```

Keep secrets out of git with `.local.yaml`:

```yaml
# ~/.facet/.local.yaml — gitignored, per-machine
vars:
  git:
    signingkey: DEADBEEF
  db_url: postgres://user:secret@localhost/dev
```

Undefined variables are a fatal error — no silent failures.

### Structured YAML values

Use `${facet:var.name|yaml}` to render a mapping, list, or scalar as one inline,
flow-style YAML value. Ordinary references continue to require strings.

```yaml
# .local.yaml
vars:
  worker_models:
    example-model:
      - local_agent_id: first
        managed_agent_id: "00123"
    unused-model: []
```

```yaml
# Config source
agents:
  models: ${facet:worker_models|yaml}
```

Use the placeholder as a complete, unquoted YAML value. Flow-style output works
at any indentation. String values are quoted, embedded newlines are escaped,
and IDs such as `"00123"` remain strings. Empty collections render as `{}` or `[]`.
References inside values are not recursively resolved. Undefined variables and
unsupported filters fail with an error. The filter serializes values; it does
not validate the destination application's schema.

Mappings merge deeply and lists are replaced by later layers. To control an
entire model mapping locally, keep model names in `.local.yaml`; `{}` does not
remove mapping keys inherited from a base or profile.

## Config Deployment

facet auto-detects the right strategy for each file:

| Source file | Strategy | Result |
|---|---|---|
| No `${facet:...}` | **Symlink** | `~/.zshrc → ~/dotfiles/configs/.zshrc` |
| Has `${facet:...}` | **Template** | Variables resolved, written as regular file |
| Directory | **Symlink** | Entire directory symlinked |
| Remote git base file or directory without `${facet:...}` | **Copy** | Materialized regular file or directory |

Config source paths are resolved relative to the layer that defined them. Local profiles still behave like today. Git-based bases are cloned to a temporary directory for the duration of `facet apply`, so inherited configs from that clone are copied or templated rather than symlinked.

When switching profiles, facet **cleans up the old profile first** — orphaned configs are removed, new ones deployed. It's always a clean slate.

## Package Installation

Packages are evaluated on every apply. Failures are **non-fatal** — facet warns and continues so one broken package doesn't block your entire setup.

Add a `check` command to skip installation when a package is already present — speeds up repeated applies:

```yaml
packages:
  # Same command everywhere
  - name: ripgrep
    check: which rg
    install: brew install ripgrep

  # Different command per OS
  - name: curl
    check:
      macos: which curl
      linux: which curl
    install:
      macos: brew install curl
      linux: sudo apt-get install -y curl
```

If `check` exits 0, the install is skipped. If `check` is omitted, the install always runs.

## Platform-Specific Configs and Hooks

Keep shared settings as strings and use `macos`/`linux` maps where platforms differ:

```yaml
configs:
  ~/.gitconfig: configs/git/shared
  ~/.facet-profiles/zsh/conf.d/platform.sh:
    macos: configs/zsh/macos.sh
    linux: configs/zsh/ubuntu.sh
  ~/.aerospace.toml:
    macos: configs/aerospace/config.toml
  "~/Library/Application Support/Code/User/settings.json":
    macos: configs/vscode/settings.json
  ~/.config/Code/User/settings.json:
    linux: configs/vscode/settings.json

post_apply:
  - name: configure-platform
    run:
      macos: bash scripts/macos/configure.sh
      linux: bash scripts/ubuntu/configure.sh
  - name: verify-shell
    run: zsh -n "$HOME/.zshrc"
```

Ubuntu uses `linux`; Facet does not distinguish Linux distributions or architectures.
Missing platform entries are explicitly skipped in apply and dry-run. Inactive
branches do not require variables, config source files, or destination environment
variables. Selected command failures remain failures. Config sources and hook commands
must be non-empty strings, and their OS maps accept only `macos` and `linux`.

Layers merge first: a same-target config replaces the whole source value or OS map.
Hooks append in layer order, even with the same name. Configs that become inactive
are cleaned up on the next configs-stage apply if Facet still owns them; other stages
leave them untouched. Package skips do not implicitly skip configs or hooks.

## Pi Extensions

facet manages Pi coding-agent extensions under the AI configuration:

```yaml
ai:
  pi:
    extensions:
      - source: npm:pi-intercom
      - source: npm:@company/internal-pi-extension
        install_env:
          NPM_CONFIG_REGISTRY: https://bnpm.byted.org
```

During the `ai` apply stage, Facet installs declared extensions with `pi install`
when they were not already recorded in Facet state and removes previously managed
extensions with `pi remove` when they are no longer declared. Each extension entry
must provide a `source`; optional `install_env` values are passed only to that
extension's `pi install` command, which is useful for internal npm registries.
Manually installed Pi extensions are not touched. Use `facet apply --force` to
reinstall unchanged managed Pi extensions.

## AI Configuration

facet configures AI coding agents — permissions, skills, and MCP servers.

```yaml
# base.yaml
ai:
  agents: [claude-code, cursor, codex, pi]
  permissions:
    claude-code:
      allow: [Read, Edit, Bash]
  skills:
    - source: "owner/repo"              # all skills from this source
    - source: "other/repo"
      skills: [code-review]             # specific skills only
  mcps:
    - name: playwright
      command: npx
      args: ["@anthropic/mcp-playwright"]
```

Skills without an explicit `agents` list default to `claude-code`, `cursor`, `codex`, `pi`, and `antigravity`; the skills CLI name for Pi is `pi`. Installs are global (`-g`). Omitting `skills` requests `--skill "*"` with explicit agent scoping. Sources include GitHub repos, private SSH URLs, and local paths.

When a previously Facet-managed skill is removed entirely, facet removes that name across all CLI-supported agents without `-a` filters. The CLI cleans both `~/.agents/skills/<name>` and its global lock entry, including when Cline or another shared consumer is detected. If Codex, Cursor, or Pi still needs the skill, shared storage remains and removal is scoped to dropped agents. An agent reduction leaving only Claude Code triggers global removal followed by native copies; native-only installs use `--copy`. Codex/Cursor/Pi still use `.agents/skills` even with `--copy`.

facet uses its existing `.state.json` to identify managed skills and leaves unrelated skill names alone. The skills CLI owns lock updates at `~/.agents/.skill-lock.json` (or `$XDG_STATE_HOME/skills/.skill-lock.json`). facet verifies global cleanup against both the lock and CLI inventory, retaining failed cleanup in existing state for retry. Named-install verification requires both lock metadata and actual installation, so stale lock entries do not become managed skills. Named installs retain their requested names with a warning if verification is unreadable. Remnants already missing from Facet state require explicit cleanup.

Skill reconciliation is tested with skills CLI 1.7.4, which uses shared storage for Pi.

For all-source skill entries, a successful apply also removes previously managed skills deleted upstream. facet uses fresh `skills add --json` results and preserves names still needed by another configured source or agent. Failed, partial, empty, or unreadable results preserve prior ownership and skip upstream-deletion cleanup. Sources without JSON installation support retain their existing behavior with a warning. No profile change is needed.

MCP servers are registered for Claude Code at user scope (`claude mcp add --scope user`); Cursor and Codex MCPs use their agent's config file. Unscoped MCPs do not target `pi`. See `facet docs ai` for details.

Manage installed skills with:

```sh
facet ai skills check    # check for available updates
facet ai skills update   # update all skills to latest
```

## Commands

### `facet scaffold`

Scaffold a new config repo. Creates the directory structure, marker file, and state directory.

```sh
facet scaffold
```

### `facet apply <profile>`

The main event. Resolves the base from `extends`, merges layers, deploys configs, runs scripts, installs packages, and records state.

```sh
facet apply work
facet apply work --dry-run         # preview what would happen, no side effects
facet apply work --force           # overwrite conflicts and reinstall unchanged Pi extensions
facet apply work --verbose         # stream stage, item, and duration diagnostics
facet apply work --skip-failure    # warn on deploy errors instead of rolling back
facet apply work --stages configs,packages  # run only specific stages
```

Switching profiles is just another apply:

```sh
facet apply personal    # old configs cleaned up, new ones deployed
```

### `facet status`

See what's active — profile, packages, configs, and whether everything is still valid.

```sh
facet status
```

### Global Flags

| Flag | Short | Default | Description |
|---|---|---|---|
| `--config-dir` | `-c` | current directory | Path to facet config repo |
| `--state-dir` | `-s` | `~/.facet` | Machine-local state directory |
| `--verbose` | `-v` | false | Stream stage, item, and duration diagnostics during apply |

## Design Principles

- **Predictable** — YAML in, deterministic output. No magic, no surprises.
- **Composable** — Base + profile + local. Three layers, clear precedence.
- **Safe** — Undefined vars fail loudly. Unmanaged files aren't touched. Rollback on failure.
- **Minimal** — One binary, three dependencies (Cobra, yaml.v3, testify). No daemon, no background process.

## License

MIT
