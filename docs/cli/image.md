---
id: cli-image
title: image
sidebar_label: image
sidebar_position: 15
description: CLI reference for gina image commands — package a project bundle as a standard OCI container image, synthesized from the project's registered state and built with buildah, natively on Linux or over ssh; list, remove and run the images on the container host.
level: intermediate
prereqs:
  - '[Gina installed globally](/getting-started/installation)'
  - '[Projects and bundles](/concepts/projects-and-bundles)'
  - '[Kubernetes & Docker deployment](/guides/k8s-docker)'
---

The `image` command group packages a project bundle as a standard [OCI](https://opencontainers.org/) container image. `image:build` synthesizes a `Containerfile` + build context from the project's **registered state** — bundles, entry file, port allocations, env model, Node engine floor — and executes the build with [buildah](https://buildah.io/), natively on Linux or on a container host reached over ssh. The command is **offline** (no framework socket needed), and the resulting image is plain OCI — it runs anywhere OCI images run: Docker, Podman, Kubernetes.

- **`image:build`** — synthesize the `Containerfile` + build context and build the image; `--emit` prints the synthesized artifact without building anything.
- **`image:list`** — list the images on the container host.
- **`image:rm`** — remove an image from the container host.
- **`image:run`** — run an image as a container on the container host.

All four resolve the container host the same way, so `image:list` always shows what `image:build` would build onto — and `image:run` runs it right there. `image:list`, `image:rm` and `image:run` are **host-level**: they take no `@<project>`. Once a container is up, the [`container`](./container.md) group lists it, reads its log, stops it and removes it.

```mermaid
flowchart LR
    A["~/.gina registry<br/>(project · ports · env model)"] --> B["synthesize<br/>Containerfile + entrypoint"]
    S["project sources<br/>(allowlisted)"] --> C["stage build context<br/>(byte-verbatim copy)"]
    B --> D{"container host"}
    C --> D
    D -->|"native<br/>(Linux + buildah)"| E["buildah build<br/>--format oci"]
    D -->|"ssh://…<br/>(tar over ssh stdin)"| E
    E --> F["OCI image<br/>EXPOSE &lt;computed port&gt;"]
```

---

## `image:build` {#imagebuild}

*New in 0.5.11*

Package a project bundle as an OCI image. You write no `Containerfile` — `image:build` derives one from what the framework already knows about the project (its `manifest.json` bundles, the port matrix, the env model, the framework version pin) and stages an allowlisted copy of the project sources as the build context. Everything the synthesis produces is standard, inspectable Containerfile syntax: `--emit` prints it so you can review — or hand-tune and build yourself — before trusting the automated path.

:::caution Builds with buildah — on Linux, natively or over ssh
buildah runs on Linux only. On macOS or Windows, point the command at a Linux **container host** over ssh — a VM, a CI runner, an OrbStack / Lima machine. The remote path streams the build context as a tar over ssh stdin into a remote temp directory — no listening socket is opened and no registry is involved. With no host resolvable (see [Container host](#container-host) below) the command fails with exit `1`, naming both descriptor surfaces.
:::

```bash
gina image:build @<project>                  # Single-bundle project, default env
gina image:build <bundle> @<project>         # Explicit bundle
gina image:build @<project> --emit           # Print the synthesized artifact, build nothing
```

A project with several bundles must name one — the error lists the candidates.

### Flags

| Flag | Description |
|------|-------------|
| `--env=<env>` | Env baked into the image. Default: the project's single non-dev env (e.g. `prod`) — the deployable artifact. A non-dev env ships the **release tree**, built in-image by `gina bundle:build` (dev/prod parity — see below). |
| `--scope=<scope>` | Target scope. Default: the project's production scope for a non-dev env, else its default scope. |
| `--tag=<ref>` | Image reference. Default `<project>/<bundle>:<env>`. |
| `--platform=<os/arch>` | `linux/arm64` or `linux/amd64`. Default: the build host's native architecture. Cross-arch builds need qemu/binfmt emulation on the build host. |
| `--start-port-from=<n>` | First in-container port (default `3100`). The `EXPOSE`d port is computed deterministically from the `gina-init` port allocator. |
| `--gina-version=<v>` | Framework version installed in the image from the npm registry. Default: the project's registered framework version. |
| `--emit` | Print the synthesized `Containerfile`, entrypoint and context manifest — build **nothing**. |
| `--format=json` | Machine-readable output (one-shot result, or the `--emit` payload). |
| `--stream` | NDJSON progress frames, one JSON object per line: `start` → `step` → `log`* → `done` \| `error`. |

### What the image contains

The synthesized image is deliberately boring, standard OCI:

- **`FROM node:<floor>-slim`** — the floor is the framework's Node engine floor (e.g. `node:22-slim`).
- **gina installed from the npm registry** at the project's registered version (`--gina-version` overrides) — the image never depends on your workstation's install.
- **Project sources copied byte-verbatim** from an allowlisted build context (config, sources, `manifest.json` — no `node_modules`, no VCS metadata).
- **Runs as the non-root `node` user.**
- **Dev/prod parity** — a non-dev `--env` runs `gina bundle:build` *inside the image* so the container ships and boots the built release tree, and the selected env is kept distinct from the project's dev env, so a production image can never start in dev-mode hot-reload.
- **Boots via `gina-init` + `gina-container`** — the foreground, daemonless launcher that forwards `SIGTERM` for graceful shutdown (Kubernetes-friendly; see the [Kubernetes & Docker guide](/guides/k8s-docker)).
- **`EXPOSE <port>` is deterministic** — computed with the same port allocator `gina-init` runs inside the container (first port from `--start-port-from`, default `3100`), so the port you map is stable across rebuilds and is reported as `exposedPort` in the build result.

#### Assets and dependencies

The build context holds `manifest.json`, `env.json`, `package.json`, `package-lock.json`, the source folder of the
bundle and `shared/`. Any other folder of the project stays out. Inside those two folders, these names are skipped at
any depth: `node_modules`, `.git`, `.gitignore`, `.DS_Store`, `logs`, `tmp`, `cache`, `releases`, and symbolic links.
Your `.gitignore` is not read, so a built file that Git ignores is copied.

When `package.json` has `dependencies`, they are installed in the image with `npm ci --omit=dev`, or with
`npm install --omit=dev` when there is no lockfile. `devDependencies` are not installed. So for compiled assets, either:

- compile them on your machine or in your CI, before `gina image:build`; or
- compile them in the image, from a build hook: put the compiler in `dependencies`, and the hook in the source folder
  of the bundle or in `shared/`.

Run the result with any OCI runtime:

```bash
podman run -d -p 3101:3101 myproject/demo:prod    # or docker run …
```

— or with [`image:run`](#imagerun), which resolves the same host and publishes the baked `EXPOSE` for you.

### Container host {#container-host}

Where the build executes, in precedence order:

1. **`GINA_CONTAINER_HOST=ssh://[user@]host[:port]`** — environment override, wins over everything.
2. **Native buildah** — Linux with `buildah` on `PATH`.
3. **`container.host`** in `~/.gina/<shortVersion>/settings.json` — the machine-level standing default:

```json
{
    "container": {
        "host": "ssh://build@lin"
    }
}
```

With none of the three available the command fails (exit `1`) naming both descriptor surfaces. A descriptor **without** a port defers entirely to your ssh config — host aliases that define their own `Port` / `ProxyCommand` (an OrbStack machine's `<name>@orb`, for instance) work as-is.

:::note Secrets are never baked
`${secret:KEY}` placeholders in the project's config ride **byte-verbatim** into the image and resolve from the *container's* environment at runtime — no secret value is ever read, resolved or baked at build time. Supply them when you run the container (`podman run -e MY_KEY=…`), not when you build it. A path declared in `settings.json > secrets.file` is looked up inside the container, and a file that is not there is no error: mount it, or give the values in the environment. See the [Secrets guide](/guides/secrets).
:::

### Examples

```bash
# Inspect the synthesized artifact without building
gina image:build @myproject --emit

# Production image for a single-bundle project
gina image:build @myproject

# Explicit bundle + env, machine-readable result
gina image:build demo @myproject --env=prod --format=json

# Stream progress as NDJSON (CI / GUI consumers)
gina image:build demo @myproject --stream

# Build on a remote Linux box
GINA_CONTAINER_HOST=ssh://build@lin gina image:build @myproject
```

### Output

In text mode (the default), a banner line is followed by the relayed buildah log, then the result line:

```text
[image:build] building myproject/demo:prod (demo@myproject, env: prod) on ssh://build@lin
STEP 1/12: FROM node:22-slim
…
[image:build] built myproject/demo:prod (sha256:…) on ssh://build@lin in 48213 ms
```

With `--emit`, the synthesized artifact is printed in three sections — the `Containerfile`, the entrypoint script, and the context manifest — and nothing is staged or built (exit `0`):

```text
# Containerfile — synthesized by `gina image:build` for demo@myproject (env: prod, scope: production)
FROM node:22-slim
…
USER node
EXPOSE 3101
ENTRYPOINT ["/app/gina-entrypoint.sh"]

# --- gina-entrypoint.sh ---
…

# --- context manifest (12 files) ---
manifest.json
src/demo/index.js
…
Containerfile
gina-entrypoint.sh
```

### JSON output

`--format=json` emits a single one-shot object on stdout after a successful build:

```json
{"project":"myproject","bundle":"demo","image":"myproject/demo:prod","tag":"myproject/demo:prod","imageId":"sha256:…","durationMs":48213,"host":"ssh://build@lin","exposedPort":3101}
```

`--emit --format=json` emits the full synthesized artifact instead — `{ project, bundle, env, scope, image, tag, exposedPort, containerfile, entrypoint, context }` — with `containerfile` and `entrypoint` as strings and `context` as the staged-file list.

`--stream` emits NDJSON frames: a `start` frame (the resolved plan: `project`, `bundle`, `env`, `scope`, `image`, `tag`, `host`, `exposedPort`), a `step` frame per phase (`stage`, then `build`), a `log` frame per build-output line, then a terminal `done` frame (carrying the one-shot shape) or `error` frame:

```json
{"type":"start","project":"myproject","bundle":"demo","env":"prod","scope":"production","image":"myproject/demo:prod","tag":"myproject/demo:prod","host":"ssh://build@lin","exposedPort":3101}
{"type":"step","name":"stage"}
{"type":"step","name":"build"}
{"type":"log","line":"STEP 1/12: FROM node:22-slim"}
{"type":"done","project":"myproject","bundle":"demo","image":"myproject/demo:prod","tag":"myproject/demo:prod","imageId":"sha256:…","durationMs":48213,"host":"ssh://build@lin","exposedPort":3101}
```

```json
{"type":"error","error":{"message":"build failed (exit 1) on ssh://build@lin — last output: … (context kept at /tmp/gina-image-build-…)"}}
```

### Exit codes

| Exit | When |
|------|------|
| `0` | The image was built and its id captured — or `--emit` printed the synthesized artifact. |
| `1` | Usage / plan error (several bundles but none named, unknown `--env` / `--scope`), no container host resolvable, context staging failed, `buildah` / `ssh` could not be spawned, or the build itself failed. |

On a build failure the reason line carries targeted hints where the log allows it — a cross-arch `exec format error` points at missing qemu/binfmt on the build host, an untrusted ssh host key points at running `ssh <target>` once to accept it — and the staged context directory is **kept** for inspection (its path is printed).

---

## `image:list` {#imagelist}

*New in 0.5.19*

List the images present on the container host. `image:list` resolves the host exactly as [`image:build`](#container-host) does — so it always shows **what `image:build` would build onto**, whether that is your local machine or a box across ssh. It takes no `@<project>`: images live on the host, not in a project.

```bash
gina image:list
gina image:list --format=json
```

Every image on the host is listed, not only the ones gina built. A synthesized image carries no gina-specific label, so there is no reliable way to tell a gina image from any other — rather than guess with a name heuristic that would quietly hide your base images, `image:list` shows you the host as it is, the same as `buildah images` or `docker images`.

### Flags

| Flag | Effect |
|------|--------|
| `--format=json` | Machine-readable output instead of the table. |

### Output

```
REPOSITORY:TAG                  IMAGE ID      SIZE    CREATED
localhost/myproject/demo:prod   dcfe41620f11  293 MB  11 days ago
docker.io/library/node:22-slim  44b5401ff810  252 MB  3 weeks ago
<none>:<none>                   f030b57bbc3a  293 MB  11 days ago
```

An **untagged** image — typically an intermediate layer, or one whose tag has been reused by a newer build — shows as `<none>:<none>`. An image carrying several tags contributes **one row per tag** (the `IMAGE ID` repeats, because it is the same image).

### JSON output

```bash
gina image:list --format=json
```

```json
{
  "host": "ssh://build@lin",
  "images": [
    { "ref": "localhost/myproject/demo:prod", "id": "dcfe41620f11", "size": "293 MB", "created": "11 days ago", "sizeBytes": 293000000, "createdAt": "2026-07-05T16:07:40.478182865Z" }
  ]
}
```

`host` is the resolved container host (`native`, or the ssh descriptor). `createdAt` is the exact RFC3339 creation time; `sizeBytes` is an approximate byte count derived from buildah's humanized size (three significant figures — sorting-safe; buildah exposes no raw byte count). `size`/`created` remain the humanized display strings the table shows.

Piping is safe — the payload is written synchronously:

```bash
gina image:list --format=json | jq -r '.images[].ref'
```

### Exit codes

| Exit | When |
|------|------|
| `0` | The host was reached and its images listed (an empty host is still `0`). |
| `1` | Unsupported `--format`, no container host resolvable, or `buildah` / `ssh` failed. |

---

## `image:rm` {#imagerm}

*New in 0.5.19*

Remove an image from the container host, by reference or by id. The image is **required** — there is no bulk delete, and no `--all`:

```bash
gina image:rm localhost/myproject/demo:prod
gina image:rm 44b5401ff810
gina image:rm localhost/myproject/demo:prod --force
```

Use [`image:list`](#imagelist) to see what is there. Removing a **tag** from an image that carries several only drops that tag; the image itself survives while another tag still points at it (the in-use refusal applies only to an image's last reference).

### Flags

| Flag | Effect |
|------|--------|
| `--force` | Remove the image even when a container still references it (`buildah rmi -f`). Without it, buildah refuses and the reason says so. |

### Exit codes

| Exit | When |
|------|------|
| `0` | The image was removed. |
| `1` | No image given, the reference is not a valid image reference, no container host resolvable, or the removal failed (e.g. the image is in use — retry with `--force`). |

:::note
The image reference is validated before it reaches the host: it must begin with an alphanumeric and contain only image-reference characters. This is what keeps a reference from being read as a flag, or from carrying anything else to a remote shell.
:::

---

## `image:run` {#imagerun}

*New in 0.5.19*

Run an image as a container on the container host — the same host [`image:build`](#container-host) builds onto, resolved the same way. Detached by default; the container id is printed on stdout.

```bash
gina image:run localhost/myproject/demo:prod
gina image:run localhost/myproject/demo:prod --name=demo
gina image:run localhost/myproject/demo:prod --publish=8080:3100 --rm
```

:::caution Runs with podman — buildah cannot run images
The rest of the group builds with [buildah](https://buildah.io/), but buildah builds images and cannot *run* them, so `image:run` drives [podman](https://podman.io/) (whose OCI runtime is crun). A **build-only host** — buildah present, podman absent — is a supported shape, and it is reported honestly rather than as an opaque exec failure:

```text
run unavailable on this host: podman not found on ssh://build@lin (buildah 1.44.0 present — build-only host); image:run needs podman + conmon
```
:::

Use the [`container`](./container.md) group to see what is running, read a log, stop a container and remove it. A detached container that exits at once has usually failed at boot: [`container:logs`](./container.md#containerlogs) says why.

### Flags

| Flag | Effect |
|------|--------|
| `--name=<name>` | Container name. Default: podman picks one. |
| `--publish=<h>:<c>[,…]` | Host:container port map(s) to publish. Default: [the port the image `EXPOSE`s](#run-ports), mapped same:same. `--publish=none` publishes nothing. |
| `--env-var=KEY=VALUE` | Set one environment variable in the container. Repeatable. Overrides `--env-file` on a duplicate key (podman's own `--env` precedence). |
| `--env-file=<path>` | Read `KEY=VALUE` lines from a **local** file. Blank lines and `#` comments are ignored. |
| `--rm` | Remove the container when it exits. |
| `--stream` | Run in the **foreground**, mirroring the container's output as NDJSON frames. |
| `--format=json` | Machine-readable result (detached): `{ host, id, name, image, ports }`. |

### Ports {#run-ports}

With no `--publish`, `image:run` publishes **the port the image itself `EXPOSE`s**, mapped same:same. That `EXPOSE` is the port [`image:build` computed](#what-the-image-contains) with the `gina-init` allocator — the port the bundle actually binds — so it is read back from the image and never recomputed here:

```bash
gina image:run localhost/myproject/demo:prod   # publishes 3101:3101 — the baked EXPOSE
curl http://127.0.0.1:3101/demo/
```

`--publish` overrides entirely, `--publish=none` disables publishing, and an image with no `EXPOSE` and no flag publishes nothing.

A container host can be set to share its own network with every container (`netns = "host"` in its `containers.conf`). podman then publishes nothing: the bundle answers on its own port, `ports` still holds the maps that were asked for, and [`container:ps`](./container.md#containerps) lists none.

### Environment values {#run-env}

`--env-var` / `--env-file` hand values to the container **without ever placing them in a process argv or a shell**: the lines ride stdin into a `0600` file (over ssh, a remote `mktemp` file a `trap` removes when the command ends), so they never appear in the host's process list. A value may contain any character except a newline, which the `KEY=VALUE` line format cannot represent; a key must match `[A-Za-z_][A-Za-z0-9_]*`.

This is how [`${secret:KEY}` placeholders](/guides/secrets) — which ride byte-verbatim into the image and resolve from the *container's* environment at runtime — are supplied when the container starts, without ever being baked:

```bash
gina image:run localhost/myproject/demo:prod --env-file=./.env.prod
gina image:run localhost/myproject/demo:prod --env-var=DB_PASSWORD=… --env-var=API_KEY=…
```

`--env-var` is repeatable, and an inline value wins over the same key in `--env-file`.

Each line of the file holds one `KEY=VALUE` pair, so a value that spans lines, such as a PEM private key, does not fit: encode it on one line (base64, for example) and decode it in the application. A malformed entry stops the command. The message names its place (a line number, or the position of the `--env-var`) and never its text, which may be a piece of a secret:

```text
line 4 of `./.env.prod`: invalid env entry, not shown because it may hold a secret — expected KEY=VALUE
```

:::note Up to 0.7.16
The message printed the malformed line itself. Check a log that holds « invalid env entry » or « invalid env key » for a line of a secret.
:::

### Output

In text mode stdout carries the **container id alone** — the progress line goes to stderr — so the id is directly capturable:

```bash
ID=$(gina image:run localhost/myproject/demo:prod)
```

```text
[image:run] starting localhost/myproject/demo:prod on ssh://build@lin (publishing 3101:3101)   ← stderr
42651ca9ea32…                                                                                  ← stdout
```

### JSON output

```json
{"host":"ssh://build@lin","id":"42651ca9ea32…","name":"demo","image":"localhost/myproject/demo:prod","ports":["3101:3101"]}
```

`id` is the **full 64-character** id podman printed — [`container:ps`](./container.md#containerps) and [`container:stop`](./container.md#containerstop) report the 12-character short id, so correlate by prefix, not equality. `name` is `null` when `--name` was not given (podman named it — `container:ps` shows what it picked). `ports` carries the maps asked of podman, as its `-p` values.

### Streaming

`--stream` runs the container in the **foreground** and mirrors it as NDJSON frames, one JSON object per line: a `start` frame, a `log` frame per output line (`stream` naming the source), then a terminal `done` frame carrying the **container's own exit code** — or an `error` frame:

```json
{"type":"start","image":"localhost/myproject/demo:prod","name":"demo","host":"ssh://build@lin","ports":["3101:3101"]}
{"type":"log","stream":"stdout","line":"[ gina ] bundle demo started"}
{"type":"done","exitCode":0}
```

The container's exit code is propagated: a non-zero `exitCode` exits `image:run` with `1`.

### Exit codes

| Exit | When |
|------|------|
| `0` | The container started and its id was captured — or, with `--stream`, it ran to completion and exited `0`. |
| `1` | Usage / validation error (no image, invalid reference, `--name`, `--publish` or env key), no container host resolvable, the host cannot run containers (podman absent), the run itself failed, or — with `--stream` — the container exited non-zero. |

Failures name the fix where the output allows it: a port already in use points at `--publish`, a name already taken points at `container:ps --all`, and an untrusted ssh host key points at running `ssh <target>` once to accept it.

---

## `image:help` / `image:man`

Print the usage summary, or the group manual, for the `image` command group:

```bash
gina image:help
gina help image
gina image:man
```
