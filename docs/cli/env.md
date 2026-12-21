---
id: cli-env
title: env
sidebar_label: env
sidebar_position: 5
description: CLI reference for gina env commands — list, add, remove, switch environments and manage environment variables for Gina bundles.
level: intermediate
prereqs:
  - '[Projects and bundles](/concepts/projects-and-bundles)'
  - '[Environments](/concepts/environments)'
---

# `gina env`

Manage environments and environment variables. Environments control how bundles are built and run (for example, `dev` or `prod`), and each environment can carry its own set of key-value variables. Configuration is stored in `env.json` at the project root.

---

## `env:list`

List all defined environments.

```bash
gina env:list
```

This is an **offline** command — it does not require the framework server.

---

## `env:add`

Add a new environment.

```bash
gina env:add <env> @<project>
gina env:add <env>
```

```bash
gina env:add staging @myproject
gina env:add staging
```

With `@<project>`, the environment is added to that project and made ready to start:
every bundle of the project gets its own ports for it, `env.json` gets a block for it
under each bundle, and the command prints `environment [ <env> ] created`. If the port
scan fails, it exits `1` and restores `env.json`, the port registries and the project
list as they were.

Without `@<project>`, the environment is registered for every project, but no bundle
gets ports for it yet. Run `gina env:add <env> @<project>` for each project whose
bundles should run in it: its bundles get their ports, and the ports of the other
environments do not change. Until then, `gina bundle:start` does not start a bundle of that
project in that environment: it says that the bundle has no port there and names
`gina env:add <env> @<project>`. *Fixed in 0.7.17:* it failed on a TypeError.

An environment applies to every bundle of a project. An environment name is made of
letters, digits, `_`, `.` and `-`, and starts with a lowercase letter, a digit, `_` or
`.`; any other name is refused, and so are `.`, `..`, `global` — the name of the
configuration overlay that applies to every environment (`<name>.global.json`) — and
the name of a property every object inherits, such as `constructor`.

---

## `env:remove`

Remove an environment.

```bash
gina env:remove <env>
```

---

## `env:use`

Switch the active environment. Affects which config block from `env.json` is
applied on the next bundle start.

```bash
gina env:use <env>
```

```bash
gina env:use prod
```

---

## `env:get`

Read the value of a specific environment variable.

```bash
gina env:get --<key> @<project>
```

---

## `env:set`

Set an environment variable.

```bash
gina env:set --<key>=<value> @<project>
```

---

## `env:unset`

Remove an environment variable.

```bash
gina env:unset --<key> @<project>
```

---

## `env:link-dev`

Link an environment to the dev slot (`dev_env`) for a project. If `def_env`
was previously the development environment, it is promoted to the new default.

```bash
gina env:link-dev <env> [@<project>]
```

```bash
gina env:link-dev staging @myproject
```

---

## Using `LOG_LEVEL` via the environment

You can override the log level for a single bundle start without persisting it
to `settings.json`:

```bash
LOG_LEVEL=debug gina bundle:start api @myapp
```

Valid values: `trace` · `debug` · `info` · `warn` · `error` · `fatal`.
See [`gina framework:set`](./framework.md#frameworkset) for the persistent alternative.
