# Lek Specification

**Status:** Draft. Implementation-agnostic. Subject to change before any 1.0.

This document defines what `lek` *is* and *does*, independent of language or
runtime. It covers the user-facing CLI, the Lekfile schema, file discovery,
lifecycle, adapter model, idempotency, state, and exit codes.

It is the source of truth for design discussions. Code should follow this
document; this document should not follow code.

---

## 1. Goals and non-goals

### Goals

- One declarative file per project (or per named context) that describes the
  full "open my dev environment" state: workspace, browser tabs, terminal
  layout with per-tab commands, editor windows.
- Symmetric `up` / `down` lifecycle. Whatever `up` opens, `down` closes.
- Idempotent `up`: running it twice does not double-open windows.
- Project-local Lekfile checked into the repo so a teammate can `lek up` and
  get the same setup.
- Best-effort across platforms and tool choices. Missing adapters degrade to a
  warning, not a crash.
- Small, composable: delegates to existing tools (a terminal multiplexer, the
  OS's "default app" handlers, the user's editor) rather than reinventing
  them.

### Non-goals

- Replacing tmux/zellij. `lek` configures a session; the multiplexer runs it.
- Replacing direnv/mise/asdf. `lek` may set env vars for spawned processes
  but does not manage shell environments.
- Browser session management beyond opening URLs.
- Window tiling/placement at pixel precision. Best-effort hints only.
- Remote/SSH orchestration. Local machine only.
- A daemon. `lek` is a one-shot CLI; state lives on disk.

---

## 2. Concepts

- **Context**: a named bundle of "what to open." Defined by a Lekfile.
- **Profile**: an optional named variant within a Lekfile (e.g. `frontend`,
  `backend`). Overlays the base configuration.
- **Lekfile**: a YAML document describing a context. Project-local
  (`.lek.yml` at a repo root) or global (under the user's config directory).
- **Adapter**: a backend that implements one of the four primitives —
  `workspace`, `browser`, `terminal`, `editor`. Multiple implementations per
  primitive (e.g. `tmux` and `zellij` for terminal multiplexing); resolved at
  runtime.
- **Lifecycle**: `up` opens, `down` closes. State tracked between runs so
  `down` knows what to undo.

---

## 3. Lekfile discovery and resolution

### 3.1 With an explicit argument

`lek up <target>` resolves `<target>` in this order; first match wins:

1. If `<target>` is a path (contains `/` or ends in `.yml`/`.yaml`), load that
   file directly.
2. If a project-local Lekfile exists in `pwd` (or any ancestor up to the
   filesystem root or a `.git` directory) and its `name:` equals `<target>`,
   use it.
3. `${XDG_CONFIG_HOME:-$HOME/.config}/lek/<target>.yml`
4. `${XDG_CONFIG_HOME:-$HOME/.config}/lek/<target>/lek.yml`
5. `$HOME/.lek/<target>.yml` (legacy location, still honoured)

`<target>` may include a profile suffix: `<target>:<profile>`. The profile is
applied after the base file is loaded.

### 3.2 Without an argument

`lek up` (no args) searches for a project-local Lekfile by walking up from
`pwd` to the nearest of:

- `.lek.yml`
- `lek.yml`
- `.lek/lek.yml`

Search stops at the first match, at the user's home directory, or at a
filesystem boundary. If none is found, exit with code 3.

### 3.3 Override

`--file <path>` (alias `-f`) bypasses discovery entirely.

---

## 4. Lekfile schema (YAML)

### 4.1 Top-level keys

| Key | Type | Required | Description |
|---|---|---|---|
| `name` | string | no | Context name. Defaults to filename stem or the directory name. |
| `description` | string | no | Free text. |
| `vars` | map<string, string> | no | User-defined variables for interpolation. |
| `env` | map<string, string> | no | Environment variables exported into spawned terminals. |
| `workspace` | object | no | See §4.3. Omit to skip workspace creation. |
| `browser` | object | no | See §4.4. Omit to skip browser. |
| `terminal` | object | no | See §4.5. Omit to skip terminal. |
| `editor` | object | no | See §4.6. Omit to skip editor. |
| `hooks` | object | no | `before` and `after` command lists. See §4.7. |
| `include` | list<string> | no | Paths to other Lekfiles, deep-merged in order before the current file. See §4.9. |
| `profiles` | map<string, object> | no | Named overlays. See §4.8. |
| `strict` | bool | no | If `true`, missing adapters are errors instead of warnings. Default `false`. |

Unknown top-level keys are an error under `strict: true`, otherwise a warning.

### 4.2 Variable interpolation

Any string value may contain `${NAME}` references. Resolution order:

1. `vars:` entries from the (merged) Lekfile.
2. Environment variables at `lek` invocation time.
3. Built-ins:
   - `${HOME}` — user home directory.
   - `${PWD}` — directory `lek` was invoked from.
   - `${PROJECT_ROOT}` — directory containing the Lekfile.
   - `${LEK_CONTEXT}` — resolved context name.
   - `${LEK_PROFILE}` — resolved profile name, or empty.

Unresolved variables are an error. Use `$${LITERAL}` to escape.

### 4.3 `workspace`

```yaml
workspace:
  create: true        # default true; if false, do not create a new workspace
  name: my-project    # optional label; used as identity for idempotency
  switch_to: true     # default true; switch focus to the new workspace
```

### 4.4 `browser`

```yaml
browser:
  app: default        # "default" honours the OS default; or an adapter name
  new_window: true    # default true
  tabs:
    - https://github.com/example/repo
    - https://localhost:3000
```

`tabs:` may be a flat list of strings, or a list of objects:

```yaml
browser:
  tabs:
    - url: https://example.com
      pinned: true     # adapter-best-effort
```

### 4.5 `terminal`

```yaml
terminal:
  multiplexer: auto   # "auto" | "tmux" | "zellij" | "none"
  emulator: default   # "default" honours $TERMINAL or OS default
  session: ${name}    # tmux/zellij session name; default = context name
  tabs:
    - name: server                # optional label
      cwd: ${PROJECT_ROOT}
      command: bin/dev
      env:
        PORT: 3000
    - name: tests
      cwd: ${PROJECT_ROOT}
      command: bin/test --watch
    - cwd: ${PROJECT_ROOT}        # name & command optional → plain shell
```

Semantics:

- `multiplexer: auto` picks `tmux` if present, else `zellij`, else `none`.
- `multiplexer: none` opens the configured emulator with native tabs (worse
  cross-emulator compatibility; provided as escape hatch).
- `command:` is run in a login shell so aliases and rc files apply. It is
  passed as a single string to the shell; it is not re-tokenised by `lek`.
- `env:` on a tab merges over the top-level `env:`.

### 4.6 `editor`

```yaml
editor:
  app: default        # honours $VISUAL / $EDITOR; or an adapter name
  new_window: true    # default true
  paths:
    - ${PROJECT_ROOT}
    - ${PROJECT_ROOT}/docs
```

A single path may also be given as `path:` instead of `paths:`.

### 4.7 `hooks`

```yaml
hooks:
  before:
    - cmd: ./bin/setup
      cwd: ${PROJECT_ROOT}
      on_failure: abort   # "abort" (default) | "warn" | "ignore"
    - cmd: docker compose up -d
  after:
    - cmd: notify-send "Ready"
      on_failure: ignore
```

`before` runs before any window is opened. `after` runs after every adapter
has finished. `cmd:` is a single string passed to the user's shell.

### 4.8 `profiles`

```yaml
profiles:
  frontend:
    terminal:
      tabs:
        - { cwd: ${PROJECT_ROOT}/web, command: npm run dev }
  backend:
    env:
      RAILS_ENV: development
    terminal:
      tabs:
        - { cwd: ${PROJECT_ROOT}/api, command: bin/dev }
```

Selecting a profile (`lek up myctx:frontend` or `--profile frontend`)
deep-merges the profile's keys over the base configuration. Lists replace
wholesale; maps merge per key. Profiles cannot define their own `profiles:`.

### 4.9 `include`

```yaml
include:
  - ../shared/base.lek.yml
```

Each included file is loaded and deep-merged in order, with the current file
applied last. Paths are resolved relative to the file containing the
`include:`. Cycles are an error.

---

## 5. CLI commands

General usage: `lek <command> [<args>] [<flags>]`

### 5.1 Global flags

| Flag | Description |
|---|---|
| `--file <path>`, `-f` | Override Lekfile discovery. |
| `--profile <name>`, `-p` | Apply a profile. Equivalent to the `:<profile>` suffix. |
| `--dry-run`, `-n` | Print actions without executing them. Exit 0 on success. |
| `--verbose`, `-v` | Verbose logging (repeatable: `-vv` for debug). |
| `--quiet`, `-q` | Suppress non-error output. |
| `--no-color` | Disable colour output. Honours `NO_COLOR` env var. |
| `--strict` | Treat missing adapters as errors. Overrides `strict:` in the file. |
| `--help`, `-h` | Show help for the current command. |
| `--version` | Print version and exit. |

### 5.2 `lek up [<target>[:<profile>]]`

Open the context.

- Loads the resolved Lekfile (§3).
- Validates against schema. On failure, exits 4 without opening anything.
- Reads existing state (§7). If the context is already active, skips
  primitives whose identity (workspace name, tmux session name, browser
  window marker, editor window marker) is already present. With `--force`,
  reopens regardless.
- Runs `hooks.before`.
- Opens, in this order: workspace, terminal, editor, browser. (Workspace
  first so subsequent windows land on it. Browser last so it doesn't steal
  focus from the editor.)
- Runs `hooks.after`.
- Writes state.

Flags: `--force`, `--no-hooks`, `--only <kind>` (repeatable; one of
`workspace|browser|terminal|editor|hooks`), `--except <kind>` (mutually
exclusive with `--only`).

### 5.3 `lek down [<target>]`

Tear down the context.

- Reads state. If absent, warns and exits 0.
- Closes in reverse order: browser, editor, terminal, workspace.
- Removes state file on success; preserves it on partial failure (exit 6).

Flags: `--force` (kill rather than ask politely), `--keep-state`, `--only`,
`--except`.

With no `<target>`, falls back to project-local discovery (§3.2).

### 5.4 `lek ls`

List known contexts. Default output: name, source path, whether currently
active. `--json` for machine-readable.

### 5.5 `lek ps`

List currently-active contexts (by reading state). Shows context name,
profile, started-at timestamp, and a summary of opened resources.

### 5.6 `lek init [<name>]`

Scaffold a new Lekfile.

- Without `<name>`: writes `./.lek.yml` if absent.
- With `<name>`: writes `${XDG_CONFIG_HOME:-$HOME/.config}/lek/<name>.yml`.
- Refuses to overwrite. `--force` overrides.
- `--from-template <template>` selects a starter (e.g. `minimal`, `web`,
  `rails`, `node`).

### 5.7 `lek edit <target>`

Open the resolved Lekfile in `$VISUAL` / `$EDITOR`.

### 5.8 `lek validate [<target>|--file <path>]`

Parse and schema-check without executing. Exit 0 on success, 4 on failure.
Reports all errors in one pass, not just the first.

### 5.9 `lek snapshot [<name>]`

Best-effort capture of the current desktop state into a Lekfile draft:
focused workspace, open browser windows/tabs (where the adapter can read
them), running terminal multiplexer sessions, open editor projects.

The output is a *draft* — explicitly marked as such with header comments —
because adapter readbacks are lossy. With `<name>`, writes to the global
config dir; otherwise prints to stdout.

### 5.10 `lek doctor`

Environment diagnostics. For each adapter kind, reports which
implementations are available, which would be selected by default, and any
configuration concerns (missing `wmctrl`, no `$EDITOR` set, etc.). Exit 0
if at least one implementation per requested kind is available, 5
otherwise.

### 5.11 `lek run <target> -- <command...>`

Run a one-off command with the same `env:`, `vars:`, and `cwd` resolution
that the context would use, without opening any windows. Useful for
scripting and CI parity. Honours `hooks.before` only with `--with-hooks`.

### 5.12 `lek help [<command>]`

Show help. Equivalent to `--help`.

### 5.13 `lek version`

Print version and platform information.

---

## 6. Adapter model

### 6.1 Kinds

Four kinds: `workspace`, `browser`, `terminal`, `editor`. Each has:

- A stable name (e.g. `tmux`, `xdg-open`, `code`).
- A platform predicate (which OSes / WMs it supports).
- An availability check (executable on PATH, required IPC socket, etc.).
- An `open(spec)` operation.
- A `close(state)` operation.
- An optional `read()` operation used by `lek snapshot`.

### 6.2 Selection

Selection per Lekfile (`workspace.app`, `browser.app`, `terminal.multiplexer`
+ `terminal.emulator`, `editor.app`):

1. If the Lekfile specifies a name and that adapter is available, use it.
2. If it specifies `default`, use the platform default chain.
3. If it specifies `auto`, pick the first available adapter from a
   well-known preference list per kind.
4. If nothing is available: warn and skip the section, or fail under
   `strict:`.

Default chains (initial):

- **Workspace**: `wmctrl` (X11), `swaymsg` (Sway), `i3-msg` (i3),
  `yabai`/`AppleScript` (macOS), `VirtualDesktop` (Windows). If none, skip.
- **Browser**: OS handler (`xdg-open` / `open` / `start`) honouring user's
  default. Named adapters (`chrome`, `firefox`, `safari`, `brave`, `edge`)
  available for explicit choice.
- **Terminal multiplexer**: `tmux`, then `zellij`, then `none`.
- **Terminal emulator** (only used when `multiplexer: none`): platform
  default, then known list (`gnome-terminal`, `kitty`, `alacritty`,
  `wezterm`, `iterm2`, `windows-terminal`).
- **Editor**: `$VISUAL`, then `$EDITOR`, then known GUI list (`code`,
  `subl`, `idea`, `nvim-qt`, `gvim`).

### 6.3 User configuration

`${XDG_CONFIG_HOME:-$HOME/.config}/lek/config.yml` may override defaults
globally:

```yaml
defaults:
  browser: { app: firefox }
  terminal: { multiplexer: zellij }
  editor:   { app: code }
```

Lekfile values take precedence over global defaults.

---

## 7. Idempotency and state

### 7.1 State file

After a successful `up`, `lek` writes:

`${XDG_STATE_HOME:-$HOME/.local/state}/lek/<context>.json`

Contents (illustrative):

```json
{
  "context": "my-project",
  "profile": "frontend",
  "started_at": "2026-04-27T09:14:00Z",
  "lekfile": "/path/to/.lek.yml",
  "lekfile_hash": "sha256:...",
  "workspace": { "adapter": "wmctrl", "id": 4, "name": "my-project" },
  "browser":   { "adapter": "xdg-open", "windows": [ {"marker": "lek:my-project"} ] },
  "terminal":  { "adapter": "tmux", "session": "my-project" },
  "editor":    { "adapter": "code", "windows": [ {"pid": 12345} ] }
}
```

State is advisory, not authoritative. `down` tolerates missing or stale
references and continues.

### 7.2 Identity rules

Each adapter declares an *identity* used for idempotent `up`:

- **Workspace**: workspace name.
- **Browser**: a window-title marker `lek:<context>` injected on open
  (where the adapter supports it). When unsupported, browser opens are
  not idempotent and `--force` is implied.
- **Terminal multiplexer**: session name.
- **Editor**: best-effort by working directory; otherwise non-idempotent.

If `up` finds an existing identity match, it skips that primitive's open
unless `--force` is given.

### 7.3 Lekfile drift

If `lekfile_hash` in state differs from the current file's hash, `up`
prints a warning and recommends `lek down && lek up`. `up` proceeds anyway
(does not auto-tear-down).

---

## 8. Exit codes

| Code | Meaning |
|---|---|
| 0 | Success. |
| 1 | Generic runtime error. |
| 2 | CLI misuse (bad flags, unknown command). |
| 3 | Lekfile not found. |
| 4 | Lekfile validation error. |
| 5 | No usable adapter for a requested kind (under `--strict` or `strict: true`). |
| 6 | Partial failure (some primitives opened/closed, others did not). |
| 7 | State conflict (e.g. `down` invoked but state owned by a different Lekfile hash and `--force` not given). |

---

## 9. Examples

### 9.1 Minimal project Lekfile

```yaml
# .lek.yml
name: blog
editor:
  paths: [ ${PROJECT_ROOT} ]
terminal:
  tabs:
    - { cwd: ${PROJECT_ROOT}, command: bin/dev }
browser:
  tabs:
    - http://localhost:3000
```

`lek up` from anywhere inside the repo opens an editor on the project, a
multiplexer session running `bin/dev`, and a browser tab on localhost.

### 9.2 Two-profile Lekfile

```yaml
name: shop
vars:
  repo: ${PROJECT_ROOT}
editor:
  paths: [ ${repo} ]
terminal:
  session: shop
profiles:
  frontend:
    terminal:
      tabs:
        - { name: web,   cwd: ${repo}/web, command: pnpm dev }
        - { name: tests, cwd: ${repo}/web, command: pnpm test --watch }
    browser:
      tabs: [ http://localhost:5173 ]
  backend:
    env: { RAILS_ENV: development }
    terminal:
      tabs:
        - { name: api,   cwd: ${repo}/api, command: bin/dev }
        - { name: jobs,  cwd: ${repo}/api, command: bin/jobs }
        - { name: psql,  cwd: ${repo}/api, command: bin/dbconsole }
    browser:
      tabs: [ http://localhost:3000 ]
```

`lek up shop:frontend` and `lek up shop:backend` give two different
layouts from one file.

### 9.3 Global config

```yaml
# ~/.config/lek/config.yml
defaults:
  browser:  { app: firefox }
  terminal: { multiplexer: tmux }
  editor:   { app: code }
```

---

## 10. Out of scope (for now)

- Window placement (geometry, tiling) beyond which workspace.
- Cross-machine / SSH orchestration.
- Daemonised idempotency (file watch, auto-restart of crashed processes).
- Browser deep-state (cookies, profiles, dev-tools).
- Capturing arbitrary running GUI apps in `snapshot`.
- Plugin API for third-party adapters. (Reserved name: `plugins:` top-level
  key.)

---

## 11. Open questions

1. Should `down` close *all* tabs of a browser window we opened, or only
   tabs that match the configured URLs? Closing the whole window is
   simpler; matching is friendlier when the user added tabs manually.
2. Should `up --force` imply `down` first, or just bypass idempotency
   checks? Currently specified as the latter.
3. Profiles: is shallow-merge or deep-merge the less surprising default?
   Currently specified as deep-merge with lists replacing.
4. Is `lek run` worth shipping in v1, or can it wait?
5. Should the schema be published as JSON Schema for editor autocompletion?
   (Strong yes from a DX perspective; cost is keeping it in sync.)
