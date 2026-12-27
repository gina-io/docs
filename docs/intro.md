---
title: What is Gina?
sidebar_label: What is Gina?
sidebar_position: 1
description: Gina is an MVC framework for Node.js and Bun with built-in HTTP/2, multi-bundle architecture, and scope-based data isolation — no Express dependency required.
level: beginner
---

# What is Gina?

**Gina** is an MVC and event-driven framework for building web applications and services on Node.js and Bun. It ships with its own HTTP/2 server, a multi-bundle process model, scope-based data isolation, and a CLI that manages the full lifecycle of your projects — from scaffolding to deployment.

:::tip Read the docs offline
On a slow or metered connection? [Download the full documentation as an offline ZIP](/download-offline) and browse every page from your own machine — no internet required.
:::

## Why Gina?

Most Node.js frameworks give you request routing and leave the rest to you. Gina gives you the full picture from day one: project structure, multi-service lifecycle, HTTP/2, and scope-based data isolation — without pulling in Express.

**Multi-bundle architecture out of the box.** Running a frontend, an API, and an admin panel as separate services is a first-class concept in Gina, not an afterthought. Each bundle gets its own process, port, and lifecycle. `gina bundle:start api @myproject` is all it takes — no Docker Compose, no custom process manager.

**HTTP/2 built in.** Gina's own server speaks HTTP/2 with an HTTP/1.1 fallback, handles session multiplexing, and manages connection errors. A new bundle serves HTTP/1.1 over `http`; two settings and a certificate turn HTTP/2 on (see [HTTPS and HTTP/2](/guides/https)).

**Structure without boilerplate overhead.** Gina enforces MVC conventions (controllers, entities, `routing.json`, templates) so every project looks the same and every developer on the team knows where to look. There is no "how should we structure this?" discussion.

**Scope-based data isolation.** `local`, `beta`, and `production` are first-class data scopes, not just environment variables. Your staging environment can share a Couchbase bucket with production without contaminating data: every document is stamped with its scope, and a query that filters on it through the `$scope` placeholder only sees its own environment.

**No Express dependency.** Gina is compatible with Express middleware but does not depend on it. You are not carrying the Express security surface, the callback-first API, or the middleware assembly overhead.

> **When Gina is not the right choice:** if you need a large plugin ecosystem, TypeScript out of the box, or a framework with a large community and Stack Overflow answers for every edge case — Express, Fastify, or NestJS are safer bets today. Gina is the right choice when you want a structured, opinionated foundation that handles the infrastructure decisions so you can focus on your application.

## Philosophy

Gina was designed to be **accessible, flexible, scalable, and maintainable**. The goal is to let developers create web applications faster without sacrificing structure.

Unlike many Node.js frameworks, Gina does not rely on Connect or Express under the hood — yet it is compatible with plugins and middleware written for those frameworks.

## Key concepts

### Projects and bundles

Gina organises your code into **projects** and **bundles**.

- A **project** is a collection of bundles. Think of it as a representation of your domain (e.g. `myproject`).
- A **bundle** is a single application or service inside a project (e.g. `frontend`, `api`, `admin`).

Each bundle runs as an independent process with its own port, configuration, and lifecycle.

### Framework as a server

Gina is both a framework and a server. When you run `gina start`, you start the framework socket server that manages your bundles. Bundles are then started, stopped, and monitored via CLI commands that communicate with that server.

### Environments

Gina distinguishes between **framework environments** (`dev`, `prod`) and **project environments** (which you define per project). Each environment can have its own hostname, port range, and build output.

In the development environment, changes to controllers, templates, and public assets are picked up **without restarting the bundle**.

## Release status

Gina publishes stable releases on npm's `latest` tag, and previews of the next release on the `alpha` tag. Gina is not yet 1.0, so a release can still change behaviour: the [migration guide](/migration) says what to change for each one. Security fixes ship in the latest release only (see the [security policy](https://github.com/gina-io/gina/blob/master/SECURITY.md)). Version 1.0.0 is planned for Q3 2027; see the [roadmap](/roadmap).

On Windows, run Gina inside WSL2 or a Docker container. See [Installation › Windows](/getting-started/installation#windows).

## Requirements

- Node.js **>= 22, < 27** (CI-tested on Node 22, 24, and 26), or the **[Bun](https://bun.sh)** runtime (**>= 1.2**)
- npm (or Bun)
- macOS or Linux. On Windows, use WSL2 or Docker ([details](/getting-started/installation#windows)).

## Next steps

- [Install Gina](./getting-started/installation)
- [Create your first project](./getting-started/first-project)
- [Add a bundle and go live](./getting-started/first-bundle)
