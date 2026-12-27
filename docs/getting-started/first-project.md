---
title: Create Your First Project
sidebar_label: First Project
sidebar_position: 2
description: Create and register your first Gina project — start the framework socket server, scaffold a project directory, and configure the development hostname.
level: beginner
prereqs:
  - '[Gina installed globally](/getting-started/installation)'
---

# Create your first project

This page walks you through starting the Gina framework server, registering a new project, and setting up hostname configuration for local development. By the end you will have a project directory ready for adding bundles.

## Start the framework

Gina is both a framework and a server. Before doing anything, start it:

```bash
gina start
```

`gina start` is an alias for `gina framework:start`. This starts the background socket server that manages your bundles.

---

## What is a project?

A **project** is a collection of bundles (applications or services). Think of it as a representation of your domain.

For example, the project `myproject` might contain a `frontend` bundle, an `api` bundle, and an `admin` bundle — each running on its own port.

---

## Create a project

```bash
gina project:add @myproject --path=~/Sites/myproject
```

This registers the project with Gina and creates the project directory at `~/Sites/myproject`.

> On Windows, run these commands in WSL2. See [Installation › Windows](/getting-started/installation#windows).

### Remove a project

```bash
gina project:rm @myproject
```

This removes the project from Gina's registry. It first asks whether to delete your source files
too: answer `n` to keep them. With `--force`, it deletes them without asking.

---

## Project directory layout

After `project:add`, your project directory looks like this:

```
myproject/
├── env.json          ← Host/port configuration per environment
├── manifest.json     ← Bundle manifest (versions, build info)
├── package.json
└── src/              ← Bundle source code lives here
```

### env.json and hostnames

`gina bundle:add` writes a host for each environment of a bundle in `myproject/env.json`. It is `localhost`, which needs no local DNS server:

```json
{
  "frontend": {
    "dev": {
      "host": "localhost"
    }
  }
}
```

The format is `{ bundle: { environment: { ... } } }` — bundle name first, then environment. To use a
name of your own, change `host` and make the name resolve to your machine (in `/etc/hosts`, for example).

---

## Next step

[Add a bundle and go live →](./first-bundle)
