---
id: cli-project
title: project
sidebar_label: project
sidebar_position: 3
description: CLI reference for gina project commands — register, remove, list, start, stop, restart, and build Gina projects and all their bundles.
level: beginner
prereqs:
  - '[Gina installed globally](/getting-started/installation)'
---

# `gina project`

Register and manage Gina projects. A project is a collection of bundles sharing a common `manifest.json` and `env.json`. These commands let you register a project directory with the framework, start, stop or restart all its bundles at once, check their status, and trigger a full project build.

---

## `project:add`

Create and register a new project directory with the Gina framework.

**From inside the project directory** (directory must already exist and its name must match `@<project>`):

```bash
mkdir <project> && cd <project>
gina project:add @<project>
```

**From any directory using `--path`:**

```bash
gina project:add @<project> --path=<dir>
```

```bash
gina project:add @myproject --path=~/Sites/myproject
gina project:add @myproject --path=./myproject
```

Gina creates the directory if it does not exist, writes `manifest.json`, `package.json`, and `env.json`, and records the project path in `~/.gina/projects.json`.

Since `0.6.9` it also writes a `.gitignore` — but **only when the project does not already have one**. Yours is never replaced or appended to, so re-running `project:add` over an existing project leaves it untouched. The scaffolded file covers the usual build output (`node_modules`, `releases`, `logs`, `tmp`) and the secret-file globs `.env`, `.env.*` and `*.env`, with `!.env.example` negations so a sample can still be committed.

Since `0.7.5` the same holds for `package.json`: `project:add` writes one **only when the project does not already have one**, and leaves an existing one exactly as it is. Up to `0.7.4` an existing `package.json` was rewritten: its `name`, `description` and `engines.node` were replaced by the project name, a template description and the Node version of the machine that ran the command, and the file was re-indented and made executable. A new `package.json` carries Gina's own Node floor in `engines.node` (`>=22`, the lower bound of Gina's own `engines.node`), ends with a newline, and is written at mode `0644`.

### Project names

Since `0.7.1`, a new project name is made of letters, digits, `_`, `.` and `-`, and
starts with a lowercase letter, a digit, `_` or `.`. `.`, `..` and the names every
object inherits, such as `constructor`, are refused. `project:add` checks the name
before it writes anything, and refuses one outside the rule with exit `1`:

```bash
gina project:add @my-app        # accepted
gina project:add @My.App        # refused: starts with an uppercase letter
gina project:add @constructor   # refused: every object inherits it
```

A project registered before this rule existed keeps working: re-running `project:add`
on a registered name does not check it, and neither does
[`project:import`](#projectimport).

### Options

| Option | Description |
|---|---|
| `--path=<dir>` | Target directory for the project. Defaults to the current working directory. |
| `--homedir=<dir>` | Not usable yet: the CLI takes `--homedir` for the directory of gina's own home, not the project's, so it does not set the project home — that stays `~/.<project>`. Do not pass it until a release fixes this. |
| `--scope=<scope>` | Register the scope if it does not exist yet (e.g. `staging`). It does not become the project's default scope — set that with [`scope:use`](/cli/cli-scope#scopeuse). |
| `--env=<env>` | Register the environment if it does not exist yet (e.g. `qa`). It does not become the project's default environment — set that with [`env:use`](/cli/cli-env#envuse). |
| `--start-port-from=<port>` | Start the port scanner from this port number. |

`--scope` and `--env` register the scope or environment when it does not exist yet, for
every project, as [`scope:add`](/cli/cli-scope#scopeadd) and [`env:add`](/cli/cli-env#envadd)
do. `project:add` checks both values against the scope and environment naming rules
before it writes anything, and refuses an invalid one with exit `1`. `project:import`
does not check them: it only accepts a scope or environment the project already lists.

Each option's value is everything after its first `=`, so a `--path` may itself
contain `=`. Since `0.7.0` a `--scope` or `--env` value holding `=` is refused as an
invalid name; before, it was cut at the `=` and the first part was registered.

---

## `project:import`

Alias for `project:add`. Re-registers a project that already exists on disk
but is missing from `~/.gina/projects.json` (e.g. after moving the machine
config or running `project:remove` without deleting the source).

```bash
gina project:import @<project>
```

`project:import` does not apply the [project naming rule](#project-names), so a
project named before `0.7.1` can still be imported.

---

## `project:rename`

Rename a project: moves the source directory, updates `manifest.json`,
`package.json`, `ports.json`, `ports.reverse.json`, and `projects.json`.

```bash
gina project:rename @<old-name> @<new-name>
```

```bash
gina project:rename @myproject @myproject-v2
```

The new name must be free: `project:rename` refuses a name another project is
registered under, and a target directory that already exists, with exit `1` and
before anything moves. In the port registries it renames only the entries of the
renamed project — another project whose name begins with the old name keeps its own.

Since `0.7.1` the new name must also follow the [project naming rule](#project-names):
`project:rename` refuses one outside it with exit `1`, before anything moves.

---

## `project:move`

Relocate a project's source directory to a new path and update its `~/.gina/` registry entry. The move is atomic (the source tree is renamed in place, preserving symlinks) and the project keeps its name — only the recorded source path changes. This is the path-changing counterpart to [`project:rename`](#projectrename).

```bash
gina project:move @<project> --to=<new-path>
```

```bash
gina project:move @myproject --to=~/Sites/relocated/myproject
```

Use `--to=` for the destination, **not** `--path=`: the framework auto-creates a `--path` directory for every `project:` command, so the destination is passed with `--to` and must not already exist (or must be empty).

`project:move` refuses to run when:

- any bundle in the project is **running** — stop them first (there is no `--force` override);
- the destination is on a **different filesystem** — a cross-device move can't be atomic, so use [`project:import`](#projectimport) at the new location instead.

Only the project's source `path` changes; its home directory (`~/.<project>`), ports, and bundle registry are name-keyed and are left untouched.

---

## `project:remove`

Unregister a project, and delete its source files unless you say no.

```bash
gina project:remove @<project>
gina project:remove @<project> --force
```

In a terminal, the command asks `Also remove project sources ? (Y/n)`. Answer `n` to keep the
project's folder; `y` deletes it with everything in it.

:::warning
`--force` deletes the project's folder without asking. Without a terminal (in a script or a CI job)
and without `--force`, the command exits with code `1` and changes nothing.
:::

---

## `project:list`

List all registered projects and their paths.

```bash
gina project:list
```

---

## `project:start`

Start all bundles defined in a project's `manifest.json`.

```bash
gina project:start @<project>
```

It runs [`bundle:start @<project>`](/cli/cli-bundle#bundle-start-exit-codes) and exits
`1` when any bundle did not start.

---

## `project:restart`

Restart all bundles in a project. Runs
[`bundle:restart`](/cli/cli-bundle#bundlerestart) for the project: each bundle is
stopped, then started again, one after another. The `--` flags you pass, such as
`--env` or `--scope`, go to each `bundle:start`.

```bash
gina project:restart @<project>
```

It exits `1` when any bundle did not restart (see
[`bundle:restart`](/cli/cli-bundle#bundlerestart)).

---

## `project:stop`

Stop all running bundles in a project.

```bash
gina project:stop @<project>
```

---

## `project:status`

Show the running/stopped state, PID, and preferred port of each bundle in a project. The `@<project>` argument is optional — with no project given, `project:status` reports every registered project, mirroring [`project:list`](#projectlist).

```bash
gina project:status @<project>
```

Report a single project's bundles:

```bash
gina project:status @myproject
```

Report every registered project at once (no argument):

```bash
gina project:status
```

**Flags**

| Flag | Description |
|------|-------------|
| `--format=json` | Emit a JSON payload instead of the human-readable text table |

### Output

Each bundle is one run-state-led line — the state label, the padded bundle name, the preferred port, and the PID when running:

```text
[ running ] api              http/2.0 dev https 4208  pid 12345
[ stopped ] web              http/1.1 dev http 3000
```

With no project argument, each project's bundles are grouped under a banner:

```text
------------------------------------
myproject
------------------------------------
[ running ] api              http/2.0 dev https 4208  pid 12345
[ stopped ] web              http/1.1 dev http 3000
```

- **`[ running ]` / `[ stopped ]`** — probed from `~/.gina/run/<bundle>@<project>.pid` with `process.kill(pid, 0)`. A stale pidfile reports `[ stopped ]` without being deleted; pidfile clean-up stays with [`bundle:stop`](/cli/cli-bundle#bundlestop).
- **`http/2.0 dev https 4208`** — preferred port. Read from `~/.gina/ports.reverse.json`. Precedence: `http/2.0 https` → `http/1.1 https` → `http/1.1 http`; `dev` env is preferred when present, otherwise the first environment in the record. A bundle with no allocated port renders as `(no port)`.

An unregistered project name exits non-zero with an error.

With `--format=json`, a named project emits a flat array of per-bundle objects:

```json
[
  {
    "bundle": "api",
    "project": "myproject",
    "framework": "0.5.5-alpha.2",
    "gina_version": null,
    "running": true,
    "pid": 12345,
    "env": "dev",
    "scheme": "http/2.0",
    "protocol": "https",
    "port": 4208,
    "ports": { "dev": { "http/2.0": { "https": 4208 } } }
  },
  {
    "bundle": "web",
    "project": "myproject",
    "framework": "0.5.5-alpha.2",
    "gina_version": null,
    "running": false,
    "pid": null,
    "env": "dev",
    "scheme": "http/1.1",
    "protocol": "http",
    "port": 3000,
    "ports": { "dev": { "http/1.1": { "http": 3000 } } }
  }
]
```

Each bundle object carries `framework` — the framework version the project resolves to (its `projects.json` pin, or the global default when unpinned) — and `gina_version`, the per-bundle `manifest.json` override (`null` unless the bundle pins a version via `--gina-version`).

The no-argument form (every project) wraps each project's array in a `{ project, bundles }` envelope:

```json
[
  { "project": "myproject", "bundles": [ /* per-bundle objects, as above */ ] }
]
```

A missing `ports.reverse.json` is tolerated — each bundle renders as `(no port)` with null port fields. One that cannot be read or parsed stops the command with `ports.reverse.json cannot be used: <reason>` and exit code 1, and so does a `ports.json` that cannot be read or parsed.

:::caution Docker bundles
Bundles running inside a Docker container write their pidfile inside the container, not on the host `~/.gina/run/` directory. Running `project:status` from a host shell reports them as `[ stopped ]` even when the container is up — use `docker ps` or `docker exec <container> gina project:status @<project>` for the container-side view.
:::

---

## `project:build`

Build all bundles in a project: each bundle's release is wiped and re-copied
from its source (the project's dev env excluded), with the same hooks as
[`bundle:build`](/cli/cli-bundle#bundlebuild).

```bash
gina project:build @<project> --env=<env> --scope=<scope> [--skip-unchanged] [--force] [--dry-run] [--format=json]
```

The flags are those of `bundle:build`, including `--skip-unchanged` and its
`GINA_BUILD_SKIPPED_BUNDLES` / `GINA_BUILD_SKIPPED_ALL` postbuild signal — see
[Skipping the copy when nothing changed](/cli/cli-bundle#skip-unchanged).

:::note Bundles restricted to certain scopes
A bundle whose `manifest.json` entry carries a `scopes` allow-list that does not
include `--scope` is **skipped**, with a notice naming the scope — one restricted
bundle never blocks a project-wide build. (`bundle:build`, which targets a bundle
by name, refuses instead.) See
[Restrict a bundle to certain scopes](/concepts/scopes#restrict-a-bundle-to-certain-scopes).
:::

---

## `project:backup`

Archive a project's source tree to a timestamped `.zip`. A support-oriented command — useful for capturing a project's state before a risky change or for moving it between machines.

```bash
gina project:backup @<project> [--out=<dir>]
```

```bash
gina project:backup @myproject                  # writes ./myproject-<timestamp>.zip
gina project:backup @myproject --out=~/backups   # choose the output directory
```

The archive is named `<project>-<YYYYMMDD-HHMMSS>.zip` and written to `--out` (default: the current directory). Only the project **source tree** is archived — `node_modules` and symlinks are skipped, so the archive stays small and portable. The command is read-only with respect to the registry.

:::note
Archives are **not** encrypted. `--with-password` is rejected rather than silently producing a plaintext archive — handle encryption at the storage layer if you need it.
:::

---

## `project:restore`

Restore a project from a `project:backup` archive and re-register it so it is immediately startable.

```bash
gina project:restore @<name> <archive.zip> --to=<path> [--force]
```

```bash
gina project:restore @myproject ./myproject-20260619-120000.zip --to=~/Sites/myproject
```

The archive is extracted to `--to`, then the project is registered under `@<name>` (allocating ports for each bundle in its `manifest.json`). The name may differ from the original, so the same command also handles rename-on-restore. Since `0.7.5` the restored `package.json` is left as it is, its `name` included; up to `0.7.4` the registration step stamped `<name>` into it. Pass `--force` to overwrite an already-registered name or a non-empty destination. After restoring you can [`gina project:start`](#projectstart) `@<name>` directly.

Since `0.7.1` a name that is not registered yet must follow the
[project naming rule](#project-names): `project:restore` checks it before it extracts
anything, and refuses one outside the rule with exit `1`. A name already registered,
which you overwrite with `--force`, is not checked.

---

## `project:man`

Render the `project` command group's manual page inline in the terminal — no browser needed. Falls back to the group's help text when no rendered manual page is available.

```bash
gina project:man
```
