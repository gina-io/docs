---
title: K8s and Docker
sidebar_label: K8s & Docker
sidebar_position: 7
description: How to run Gina bundles in Docker containers and Kubernetes pods — gina-init bootstrap, gina-container foreground launcher, signal propagation, V8 pointer compression, and Redis session storage.
level: expert
prereqs:
  - '[Docker](https://docs.docker.com/get-started/)'
  - '[Kubernetes](https://kubernetes.io/docs/tutorials/kubernetes-basics/)'
  - '[gina CLI](/cli/)'
  - '[Linux process signals](https://man7.org/linux/man-pages/man7/signal.7.html)'
---

# K8s and Docker

Running a Gina bundle inside a Docker container or a Kubernetes pod requires a
different launch strategy than a typical workstation setup. Because each Gina bundle runs as an independent Node.js process, the container must handle signal propagation and graceful shutdown correctly. Two dedicated binaries replace the usual `gina bundle:start` + `gina tail` pair:

| Binary | Role |
|---|---|
| `gina-init` | Generates the `~/.gina/` state the framework needs, from env vars or a config file. Run once before the bundle starts. |
| `gina-container` | Starts one bundle as a foreground process, forwards signals, exits with the bundle's exit code. |

---

## Why `gina bundle:start` does not work in containers

On a workstation, the normal launch sequence is:

```bash
gina start
gina bundle:start api @myproject
gina tail
```

`gina bundle:start` spawns the bundle as a **detached** background process.
`gina tail` then keeps the terminal busy.

In a container this creates a signal propagation gap:

- Docker and K8s send `SIGTERM` to the **foreground process** (`gina tail`).
- The bundle is detached — it never receives `SIGTERM`.
- K8s waits for `terminationGracePeriodSeconds`, then sends `SIGKILL`.
- The bundle is killed abruptly, dropping in-flight requests.

---

## `gina-init` — bootstrap `~/.gina/` without the CLI ceremony

On a workstation, `~/.gina/` is populated by running a sequence of gina CLI
commands (`project:add`, `port:reset`, etc.) that require the framework socket
server to be running. This ceremony is impractical in containers.

`gina-init` replaces it with a single command that writes the 4 files the
framework boot sequence requires:

| File | Purpose |
|---|---|
| `~/.gina/projects.json` | Project metadata (paths, envs, scopes, protocols) |
| `~/.gina/ports.json` | Port → `bundle@project/env` mapping |
| `~/.gina/ports.reverse.json` | `bundle@project` → env → protocol → scheme → port |
| `~/.gina/${version}/settings.json` | Framework runtime settings (dirs, log level, …) |

No framework socket server is needed. `gina-init` is idempotent — safe to run
on every container start.

### Input

`gina-init` reads env vars. A JSON config file can be provided via
`--config=<path>` or `GINA_INIT_CONFIG`. **Env vars always take priority over
the config file.**

#### Required

| Variable | Description |
|---|---|
| `GINA_PROJECT_NAME` | Project name (must match what `gina-container` uses) |
| `GINA_BUNDLES` | Comma-separated list of bundle names |

#### Optional

| Variable | Default | Description |
|---|---|---|
| `GINA_PROJECT_PATH` | `/app` | Project source root inside the container |
| `GINA_PROJECT_HOME` | `HOME/.<project>` | Project homedir (for bundles, releases, logs) |
| `GINA_ENVS` | `dev,prod` | All supported environments |
| `GINA_DEF_ENV` | `dev` | Default environment |
| `GINA_DEV_ENV` | same as `GINA_DEF_ENV` | Alias used to detect dev mode |
| `GINA_SCOPES` | `local,production` | All supported scopes |
| `GINA_DEF_SCOPE` | `local` | Default scope |
| `GINA_PROTOCOLS` | `http/1.1,http/2.0` | Supported protocols |
| `GINA_DEF_PROTOCOL` | `http/2.0` | Default protocol |
| `GINA_SCHEMES` | `http,https` | Supported schemes |
| `GINA_DEF_SCHEME` | `https` | Default scheme |
| `GINA_PORT_START` | `3100` | First port to allocate |
| `GINA_RUNDIR` | `~/.gina/run` | PID/lock file directory |
| `GINA_LOGDIR` | `~/.gina/log` | Log directory |
| `GINA_TMPDIR` | system tmpdir | Temporary file directory |
| `GINA_LOG_LEVEL` | `info` | Log level (`trace` `debug` `info` `warn` `error` `fatal`) |
| `GINA_TIMEZONE` | `TZ` env or `UTC` | Timezone |
| `GINA_HOMEDIR` | `HOME/.gina` | Overrides the `~/.gina/` root directory |
| `GINA_INIT_CONFIG` | — | Path to a JSON config file (env vars override) |

#### JSON config file

Instead of individual env vars, you can mount a JSON config file:

```json
{
    "project_name": "myproject",
    "bundles": ["api", "web"],
    "path": "/app",
    "envs": ["dev", "prod"],
    "def_env": "prod",
    "dev_env": "dev",
    "def_protocol": "http/2.0",
    "def_scheme": "https",
    "port_start": 3100,
    "log_level": "info",
    "timezone": "UTC"
}
```

```bash
gina-init --config=/etc/gina/init.json
# or
GINA_INIT_CONFIG=/etc/gina/init.json gina-init
```

Since 0.7.5 the file may carry `//` comment lines and a trailing comma (with a
warning), as gina's other JSON files may. A file that is still not JSON stops
`gina-init` with exit code 1 and names it:

```text
[gina-init] failed to parse config file: could not parse `/etc/gina/init.json`: Expected ',' or '}' after property value in JSON at position 52 (line 4 column 1)
```

### Port allocation

`gina-init` allocates one port per `(bundle, env)` pair for each active
`(protocol, scheme)` combination, starting from `GINA_PORT_START`.
`http/2.0 + http` (h2c) is always skipped — it is not used in practice.

With 3 bundles, 2 envs, and the default protocols/schemes this allocates
**18 ports**: 6 for `http/1.1+http`, 6 for `http/1.1+https`, 6 for `http/2.0+https`.

The groups are filled in that order; inside a group, the ports go bundle by bundle, then environment by
environment. With one bundle and the defaults:

| | `dev` | `prod` |
|---|---|---|
| `http/1.1` + `http` | 3100 | 3101 |
| `http/1.1` + `https` | 3102 | 3103 |
| `http/2.0` + `https` (default) | 3104 | 3105 |

So a bundle does not listen on `GINA_PORT_START` itself, unless it is the first one, in the first environment, over
`http/1.1` + `http`. After `gina-init`, `~/.gina/ports.json` gives the port to expose.

---

## `gina-container` — foreground bundle launcher

`gina-container` starts a single bundle as a **non-detached foreground child
process** and owns the full shutdown lifecycle:

1. K8s sends `SIGTERM` to the launcher (PID 1 or a direct init child).
2. The launcher forwards `SIGTERM` to the bundle.
3. The bundle drains in-flight requests (`GINA_SHUTDOWN_TIMEOUT`), then exits
   with code 143.
4. The launcher exits with the same code.

```bash
gina-container <bundle> @<project>
```

### The image must contain `manifest.json`

The bundle reads the project's `manifest.json` when it boots, so the launcher
cannot start a bundle without it. Commit it with the project, or create it in
the image with the two commands below. Run them before `gina-init`, with the
project name `gina-init` uses:

```dockerfile
# No committed manifest.json: create it, and register the bundle's source
RUN gina project:add @myproject --path=/app \
 && gina bundle:add api @myproject --import
```

`gina bundle:add --import` registers a bundle whose source is already in
`src/<bundle>`, and leaves that source as it is.

Since 0.7.5, a project root with no `manifest.json` stops the launcher with exit
code `1` and this message:

```text
[ gina-container ] manifest.json not found in /app
  The bundle reads it at boot. Commit it with the project, or create it in the image:
    gina project:add @myproject --path=/app
    gina bundle:add api @myproject --import
```

A `manifest.json` that is not valid JSON once its comments are ignored (`//` lines
and a `/** … */` docblock are accepted since 0.7.5), or that does not list the
bundle, stops it with `[ gina-container ] manifest.json cannot be used: <reason>`.
Before 0.7.5 the launcher fell back to `bundles/<bundle>/index.js`, a path a
checkout does not have, and reported that path as missing; where the path
existed, the bundle started and then failed on the manifest.

Since 0.7.4 a bundle that cannot bind its port (another program holds it, or `EACCES`)
ends its boot with exit code `1` and the line
`[ FRAMEWORK ] abort: could not listen on port <port>: <code> (…)` on stderr, so the
launcher exits `1`: a restart policy that acts on failures (`on-failure`) sees it. It
used to exit `0`.

Since 0.6.30 the launcher also applies the [container logging preset](#stdout-logging)
itself: unless `GINA_LOG_STDOUT` is already set in the container's environment, it sets
it to `true` before its own logger and the bundle's initialise — JSON lines on stdout, no
MQ transport. There is no MQ listener in this topology; without the preset both the
launcher and the bundle kept dialling `127.0.0.1:8125`. Set `GINA_LOG_STDOUT=false` to
keep the transport, or `GINA_LOG_FORMAT=text` to keep the coloured text while the dial
stays skipped. Since 0.7.5 `gina-init` applies the same preset to its own process: it
used to dial `127.0.0.1:8125` once at every container start.

| Variable | Default | Description |
|---|---|---|
| `GINA_LOG_STDOUT` | `true` (applied by `gina-init` and the launcher when unset) | Container logging preset — JSON lines, MQ transport skipped. Set `false` to keep the transport. |
| `GINA_HOMEDIR` | `HOME/.gina` | The `~/.gina/` root, as `gina-init` writes it. Read since 0.7.5; before, the launcher always read `HOME/.gina`. |
| `GINA_LOG_FORMAT` | — | `json` or `text` — the explicit output-format override; wins over the preset for the format only. |
| `GINA_SHUTDOWN_TIMEOUT` | `10000` | Graceful drain window in ms. Keep below `terminationGracePeriodSeconds`. |
| `GINA_MAINTENANCE` | — | `1` or `true` boots the bundle with [maintenance mode](/guides/maintenance-mode#turning-it-on) ON, exactly as `server.maintenance.enabled: true` would; close-only — `0`, `false` or unset leave the configured state. Since 0.6.32. |
| `NODE_ENV` | project `def_env` | Overrides the runtime environment. |
| `NODE_SCOPE` | project `def_scope` | Overrides the runtime scope. |

Since 0.7.17 every other `GINA_*`, `VENDOR_*` and `USER_*` variable of the container reaches the
bundle's `getEnvVar()` too, `GINA_CULTURE` for instance; before, only the ones the launcher sets
itself did. The launcher's own values (the version, the paths, and what it reads from
`settings.json`, such as the log level) are not replaced by the container's.

---

## Liveness and readiness probes

Every Gina bundle serves a built-in, ungated liveness endpoint on **both**
engines — the Isaac engine (the default) and the Express engine:

```
GET  /_gina/health/check  →  200  {"status":"healthy","timestamp":"<ISO>"}
HEAD /_gina/health/check  →  200  (the same headers, no body)
```

It exposes no process state, carries no admin allowlist, and answers
off-loopback, so a kubelet or Docker probe reaches it directly. Since 0.7.1 it
also answers `HEAD`, for a load balancer that probes without reading a body,
and ignores a query string, so a monitor that adds one to defeat a cache gets
the same `200`. Wire it as a Kubernetes liveness probe:

```yaml
livenessProbe:
  httpGet:
    path: /_gina/health/check
    port: <bundle-port>
  initialDelaySeconds: 5
  periodSeconds: 10
```

…or as a Docker `HEALTHCHECK`:

```dockerfile
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s \
  CMD node -e "require('http').get('http://127.0.0.1:<bundle-port>/_gina/health/check', r => process.exit(r.statusCode === 200 ? 0 : 1)).on('error', () => process.exit(1))"
```

The `node:<version>-slim` images hold no `curl`, so the probe runs on Node.js. For a bundle on `https`, use
`require('https')` and pass `{ rejectUnauthorized: false }` as the second argument of `get`: the certificate does
not name `127.0.0.1`.

:::note Liveness vs. readiness
`/_gina/health/check` returns `200` as soon as the HTTP server is listening — it
is a **liveness** signal (the process is up), not a **readiness** signal (safe to
route traffic). During the graceful drain window (the bundle keeps serving
in-flight requests after `SIGTERM` — see the `gina-container` launcher above) the
endpoint still returns `200`. A drain-aware **readiness** endpoint
(`/_gina/health/ready`, returning `503` once draining begins) is a planned
follow-up; until then, give the load balancer a `preStop` sleep so it stops
routing before `SIGTERM`.

If you build that readiness endpoint yourself and use
[maintenance windows](/guides/maintenance-mode#kubernetes-and-health-probes),
every probe that targets it must carry the bypass key.
:::

### When a probe fails on a blocked bundle

The health endpoint is answered on the bundle's main thread. A request that blocks that
thread (a long synchronous body parse, action or render) also stops the probe's answers,
and the orchestrator ends the process once the probe has failed enough times, usually
before the bundle could log anything about it. Turn on the
[stall watchdog](/guides/logging#stall-watchdog) (`settings.json > server.stallWatchdog`):
a worker thread writes one `crit` line to the container's stdout while the main thread is
still blocked, naming where it is blocked (its call frames, on Node) and the requests in
flight, so the container log you read after the restart says what held the bundle. Keep
its `threshold` (5 s by default) below the time your probe takes to fail
(`periodSeconds` × `failureThreshold`, plus `timeoutSeconds`), with room for the frames
to be read (some milliseconds, about three seconds at most), or the process can be ended
before the line is written.

---

## Base image

The examples below use `node:22-slim`. For production, consider a pointer-compressed
base image — see [V8 pointer compression](#v8-pointer-compression) for details and
a ~50% memory reduction at no API cost.

---

## Dockerfile — bootstrap at build time

The simplest pattern bakes `~/.gina/` into the image during `docker build`.
This works well when the bundle, env, and port config are fixed per image.

```dockerfile
FROM node:22-slim
# or: FROM platformatic/node-caged:22   (pointer compression, ~50% less heap)

# Install gina globally
RUN npm install -g gina

# Copy project sources, manifest.json included
COPY . /app
WORKDIR /app

# No committed manifest.json? Create it here, before gina-init
# (see "The image must contain manifest.json" above):
# RUN gina project:add @myproject --path=/app \
#  && gina bundle:add api @myproject --import

# Bootstrap ~/.gina/ — runs once at build time, no socket server required.
# Port 3104 maps to api@myproject/dev over http/2.0 and https (see "Port allocation").
# For a separate production image, set all three here, and build the release
# after gina-init, because outside the development environment the launcher
# starts the built release, not the sources:
#   GINA_DEF_ENV=prod  GINA_DEV_ENV=dev  GINA_DEF_SCOPE=production
#   RUN gina-init && gina bundle:build api @myproject --env=prod --scope=production
# The production port is then 3105: use it in EXPOSE.
ENV GINA_PROJECT_NAME=myproject \
    GINA_BUNDLES=api \
    GINA_PROJECT_PATH=/app \
    GINA_DEF_PROTOCOL=http/2.0 \
    GINA_DEF_SCHEME=https \
    GINA_PORT_START=3100

RUN gina-init

EXPOSE 3104

CMD ["gina-container", "api", "@myproject"]
```

---

## Dockerfile — bootstrap at runtime

If the port or env must be determined at container start (e.g. a single image
used for both `dev` and `prod` with different K8s env vars), run `gina-init`
in the entrypoint instead:

```dockerfile
FROM node:22-slim
# or: FROM platformatic/node-caged:22

RUN npm install -g gina

COPY . /app
WORKDIR /app

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
CMD ["api", "@myproject"]
```

`entrypoint.sh`:

```bash
#!/bin/sh
set -e

BUNDLE="$1"
PROJECT="$2"

# Bootstrap ~/.gina/ from env vars set by the K8s Pod spec or docker run.
# GINA_PROJECT_NAME, GINA_BUNDLES, GINA_DEF_ENV, etc. must be in the environment.
gina-init

exec gina-container "$BUNDLE" "$PROJECT"
```

---

## Before you scale past one replica

A single gina pod keeps four kinds of state in process memory or on its own
disk. Every one of them is correct for `replicas: 1` and wrong the moment a
second pod starts serving the same traffic — and the failures are quiet, not
loud: a user is logged out when the load balancer moves them, a cached page is
stale on one pod and fresh on another, a job runs twice or vanishes, an uploaded
file is visible only to the pod that received it.

Wire all four before raising `replicas`:

| State | Per-pod default | What to wire | Guide |
|---|---|---|---|
| **Sessions** | in-memory store | Redis session store | [Sessions](/guides/sessions) |
| **Render / output cache** | `memory` strategy | `redis` strategy (shared L2) | [Caching](/guides/caching) |
| **Async jobs** | memory store, or SQLite on the pod's own disk | a shared connector store | [Async jobs](/guides/async-jobs) |
| **Object storage** | local filesystem driver | a shared adapter, or a shared root | [Object storage](/guides/storage) |

```mermaid
flowchart LR
    LB([Load balancer]) --> P1[Pod 1]
    LB --> P2[Pod 2]
    LB --> P3[Pod 3]
    P1 --> R[(Redis: sessions + cache L2)]
    P2 --> R
    P3 --> R
    P1 --> J[(Connector job store)]
    P2 --> J
    P3 --> J
    P1 --> S[(Shared object storage)]
    P2 --> S
    P3 --> S
```

Nothing else in gina holds cross-request state, so once these four point at
shared backends the bundle is stateless and horizontal scaling is a matter of
raising `replicas`.

:::tip Verifying it
Scale to two replicas and exercise one flow per row: sign in and reload until
the balancer moves you (sessions), request a cached route from both pods
(cache), enqueue a job and read its status (jobs), upload a file and fetch it
back (storage). Every failure mode above is silent, so a meaningful smoke needs
the read to land on a *different* pod than the write did.
:::

## Kubernetes

### Pod spec

```yaml
apiVersion: v1
kind: Pod
spec:
  terminationGracePeriodSeconds: 30
  containers:
    - name: api
      image: myregistry/myproject-api:latest
      ports:
        # api@myproject/prod over http/2.0 and https, with two bundles (see "Port allocation")
        - containerPort: 3109
      env:
        # gina-init — bootstrap
        - name: GINA_PROJECT_NAME
          value: myproject
        - name: GINA_BUNDLES
          value: api,web
        - name: GINA_PROJECT_PATH
          value: /app
        - name: GINA_DEF_PROTOCOL
          value: http/2.0
        - name: GINA_DEF_SCHEME
          value: https
        - name: GINA_PORT_START
          value: "3100"
        - name: GINA_LOG_LEVEL
          value: info
        # gina-container — runtime
        - name: NODE_ENV
          value: prod
        - name: NODE_SCOPE
          value: production
        # Keep below terminationGracePeriodSeconds to leave time for the
        # launcher to exit cleanly after the bundle finishes draining.
        - name: GINA_SHUTDOWN_TIMEOUT
          value: "25000"
      lifecycle:
        preStop:
          exec:
            # Give the load balancer time to stop routing before SIGTERM.
            command: ["/bin/sh", "-c", "sleep 3"]
```

### Deployment with ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: myproject-gina-config
data:
  GINA_PROJECT_NAME: myproject
  GINA_BUNDLES: api
  GINA_PROJECT_PATH: /app
  GINA_DEF_PROTOCOL: http/2.0
  GINA_DEF_SCHEME: https
  GINA_PORT_START: "3100"
  GINA_LOG_LEVEL: info
  NODE_ENV: prod
  NODE_SCOPE: production
  GINA_SHUTDOWN_TIMEOUT: "25000"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myproject-api
spec:
  replicas: 3
  template:
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: api
          image: myregistry/myproject-api:latest
          envFrom:
            - configMapRef:
                name: myproject-gina-config
          ports:
            # api@myproject/prod over http/2.0 and https, with one bundle (see "Port allocation")
            - containerPort: 3105
```

:::caution `replicas: 3` needs shared state first
This manifest scales to three pods. On the defaults — in-memory sessions, the
`memory` cache strategy, a pod-local job store and the local-filesystem storage
driver — that produces random logouts, inconsistent cached pages, and jobs and
uploads that only one pod can see. Work through
[Before you scale past one replica](#before-you-scale-past-one-replica) first.
:::

:::note What the env surface is, and is not
`GINA_*` and `NODE_*` variables are **selectors** — which project, which
bundles, which environment and scope, which ports, which log level — plus
`${secret:}` resolution for credentials. They are not an arbitrary-key override
mechanism: you cannot set an unrelated bundle-config value by inventing an
environment variable for it. Bundle configuration lives in the bundle's own JSON
config, with secrets pulled in via `${secret:}`. See [Secrets](/guides/secrets).
:::

---

## Service discovery

gina needs no service-discovery client. `self.query()` accepts any hostname, so
in Kubernetes the answer is the platform's own: give each service its normal
`Service` DNS name and put that name in the calling bundle's env config.

```json title="src/<bundle>/config/env.json"
{
  "prod": {
    "myproject/api": {
      "host": "myproject-api.default.svc.cluster.local",
      "port": 3105
    }
  }
}
```

Cross-service request correlation rides along automatically — `self.query()`
propagates `X-Request-Id` and echoes it as a response header.

### Balancing bundle-to-bundle calls

When the upstream serves HTTP/2 (the `gina-init` default), `self.query()` multiplexes
every call to it over **one cached HTTP/2 session** — one TCP connection. A `Service` balances per *connection* (the kube-proxy
default, like any TCP load balancer), so all of a caller's traffic to that upstream lands
on the one pod its connection reached, until the session is replaced. Two ways out:

- Balance per **request** with an HTTP-aware ingress or a service mesh, which sees each
  stream.
- Keep the L4 `Service` and raise the caller's session pool —
  `server.query.http2SessionPool` (default `1`, up to `50`) opens that many sessions per
  upstream and hands calls to them in turn, so a per-connection balancer can place each
  session on a different pod. Measured through a per-connection round-robin proxy over two
  replicas: a pool of 1 put 40 of 40 calls on one replica, a pool of 2 split them 20 / 20.
  See [Session pool](/guides/http2-resilience#session-pool).

Sessions are long-lived: an upstream closes one only after
`http2Options.sessionIdleTimeout` (120 s) without a request, so a fresh replica picks up
traffic as sessions are replaced, not at once.

### Overriding the resolver

When cluster DNS is not the resolver you want for a given scope, set
`server.resolvers` in the same `env.json`. Entries are matched by `scope`:

```json title="src/<bundle>/config/env.json"
{
  "prod": {
    "server": {
      "resolvers": [
        {
          "scope": "production",
          "nameservers": ["10.96.0.10"]
        }
      ]
    }
  }
}
```

Leave `resolvers` empty — the template default — to use the pod's own resolver
configuration, which is what you want in almost every cluster.

---

## Circuit breaking between services

During a rollout, a crash-loop, or a node drain, a downstream service can be
gone for tens of seconds. Without a breaker every caller keeps paying the full
timeout-and-retry cost per request — request threads pile up in the healthy
pods precisely when traffic is being rebalanced onto them. `self.query()`
ships an opt-in per-authority circuit breaker for exactly this window:

```json title="src/<bundle>/config/settings.json"
{
  "server": {
    "query": {
      "circuitBreaker": {
        "enabled": true,
        "failureThreshold": 5,
        "cooldown": "30s"
      }
    }
  }
}
```

After 5 consecutive transport-class failures to one authority — each one a
call whose own retries were already exhausted — the circuit opens and further
calls fail fast with a machine-readable error (`code: "CIRCUIT_OPEN"`,
`status: 503`, `retryable: false`, plus `authority` and `retryAfterMs`) instead
of waiting out another timeout. After the cooldown, one request is let through
as a probe: if the upstream answers, the circuit closes; if not, it re-arms.

Notes that matter in a cluster:

- **Only transport failures count** — connection refused/reset, timeouts, and
  the HTTP/2 transport error family. An application response (a `404`, a
  `422`, a `500` from your own handler) never trips the breaker: the upstream
  answered, so it is not down.
- **State is per pod and per authority**, held in the bundle process. It
  resets on restart — a fresh pod starts with every circuit closed. Replicas
  do not share breaker state, and that is the intended shape: each pod
  discovers upstream health through its own traffic.
- **Fire-and-forget calls** (`critical: false`) rejected while the circuit is
  open are swallowed log-only, matching their normal error contract — and they
  are never used as the recovery probe.
- The breaker complements — it does not replace — [liveness and readiness
  probes](#liveness-and-readiness-probes): probes decide when a pod receives
  traffic; the breaker decides how callers behave while the platform converges.

---

## Stdout logging

In containers, coloured multi-line log output is not useful — log collectors
expect one JSON line per event. Two environment variables switch the logger to
JSON output:

- **`GINA_LOG_FORMAT=json`** — emit JSON lines on stdout. The default is `text` (the
  coloured, human-readable format), so `docker logs` is unchanged unless you opt in.
- **`GINA_LOG_STDOUT=true`** — the container preset: emits JSON **and** skips the
  MQ transport (there is no MQ listener inside a container). Kept for back-compat;
  it implies JSON output. **`gina-container` applies this preset itself when the
  variable is unset (0.6.30), and so does `gina-init` (0.7.5)**, so under that launcher — and in every image built by
  `gina image:build` — JSON is the default; `GINA_LOG_STDOUT=false` opts out.

```yaml
env:
  - name: GINA_LOG_STDOUT
    value: "true"
  # or, to emit JSON while keeping the MQ transport:
  # - name: GINA_LOG_FORMAT
  #   value: "json"
```

:::caution Containers that run a framework daemon
If your container starts a daemon (`gina start`, then `gina bundle:start`, with
`gina tail` as the foreground process), do **not** set `GINA_LOG_STDOUT=true`: the MQ
transport it disables is the channel `gina tail` reads, and the daemon discards the
bundle's own stdout once the bundle has started. Set `GINA_LOG_FORMAT=json` on the
`gina tail` process instead — from 0.6.30 it renders every relayed line as one JSON
object — see [Logging → containers that run a framework daemon](/guides/logging#containers-that-run-a-framework-daemon).
:::

Each log line is emitted as one JSON object:

```json
{"ts":"2026-03-21T14:23:01.123Z","level":"info","bundle":"frontend@myproject","message":"Server started on port 3100","group":"frontend@myproject","msg":"Server started on port 3100"}
```

`bundle` and `message` are the canonical fields; `group` and `msg` are kept as
back-compat aliases for collectors configured against earlier Gina versions.
Compatible with `kubectl logs`, Fluentd, Datadog, and any other log collector
that reads container stdout.

---

## SSL certificates

`gina-init` does not create SSL certificates: you provide them, one set per scope
and host. Each bundle's `settings.server.json` points at them through
`${GINA_HOMEDIR}` paths, which are also the framework's defaults:

```json
{
  "credentials": {
    "privateKey":  "${GINA_HOMEDIR}/certificates/scopes/${scope}/${host}/private.key",
    "certificate": "${GINA_HOMEDIR}/certificates/scopes/${scope}/${host}/certificate.crt",
    "ca":          "${GINA_HOMEDIR}/certificates/scopes/${scope}/${host}/ca_bundle.crt"
  }
}
```

In a container, `${GINA_HOMEDIR}` is the `GINA_HOMEDIR` environment variable when
it is set (since 0.7.5) and `HOME/.gina` otherwise. For a container that runs as a
`node` user whose home is `/home/node`, mount your certificates as a K8s Secret at
`/home/node/.gina/certificates/scopes/<scope>/<host>/`:

```yaml
volumeMounts:
  - name: tls
    mountPath: /home/node/.gina/certificates/scopes/production/api.myproject.app
    readOnly: true
volumes:
  - name: tls
    secret:
      secretName: myproject-api-tls
```

An https bundle whose certificates are not at that path stops at boot with an
`ENOENT` error naming the file it could not open.

---

## V8 pointer compression

Node.js built with `--experimental-enable-pointer-compression` uses 32-bit offsets
instead of 64-bit pointers inside the V8 heap. The result is a consistent **~50%
reduction in heap memory** for all pointer-heavy structures — objects, arrays,
routing tables, template caches, entity results.

Gina detects this at startup and logs:

```
[gina] V8 pointer compression active — heap limit: 4096 MB per isolate
```

It also sets `process.env.GINA_V8_POINTER_COMPRESSED=true` so connectors and
bundle code can react to it.

### Ready-to-use images

| Image | Pointer compression | Full ICU | Notes |
|---|---|---|---|
| `node:22-slim` | ✗ | ✗ | Official image, standard build |
| `platformatic/node-caged:22` | ✓ | ✗ | Pre-built, Debian bookworm |
| Custom build (see below) | ✓ | ✓ | Recommended for production |

`full-icu` matters for gina's locale and I18n system. `platformatic/node-caged`
uses the default `small-icu` — dates, number formatting, and currency may behave
unexpectedly without the full ICU data. If your bundles use `region`, `culture`,
or `Intl` APIs, use a custom build or add `full-icu` as an npm package.

### Building your own pointer-compressed Node.js image

```dockerfile
FROM debian:bookworm-slim AS build

ARG NODE_VERSION=22.14.0

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential python3 ca-certificates curl xz-utils gnupg ccache \
    && rm -rf /var/lib/apt/lists/*

RUN curl -fsSLO "https://nodejs.org/dist/v${NODE_VERSION}/node-v${NODE_VERSION}.tar.xz" \
    && tar -xJf "node-v${NODE_VERSION}.tar.xz" -C /usr/src \
    && rm "node-v${NODE_VERSION}.tar.xz"

WORKDIR /usr/src/node-v${NODE_VERSION}
RUN CC="ccache gcc" CXX="ccache g++" \
    ./configure \
        --prefix=/usr/local \
        --with-intl=full-icu \
        --experimental-enable-pointer-compression \
    && make -j$(nproc) \
    && make install DESTDIR=/node-dist

FROM debian:bookworm-slim AS runtime
COPY --from=build /node-dist/usr/local /usr/local
RUN groupadd --gid 1000 node \
    && useradd --uid 1000 --gid node --shell /bin/bash --create-home node
USER node
CMD ["node"]
```

For ARM64 hosts, add `-march=armv8-a+crypto` to `CFLAGS`/`CXXFLAGS` to enable
hardware AES-GCM and SHA-2 acceleration — every TLS handshake on HTTP/2 benefits.

### The 4 GB heap ceiling

Pointer compression trades the unlimited heap of a standard build for a hard
**4 GB ceiling per V8 isolate**. In gina's model:

- Each bundle is a separate OS process — each gets its own 4 GB.
- The libuv thread pool (`UV_THREADPOOL_SIZE`) uses OS threads, not V8 isolates —
  they do **not** count against the 4 GB.
- Setting `--max-old-space-size` above `4096` has no effect and is silently ignored.

**When 4 GB is enough (most cases)**

A typical gina bundle — routing table, swig template cache, active sessions,
recent entity results — uses well under 1 GB at any realistic request volume.
The 50% memory saving means you can run twice as many bundle pods on the same nodes.

**When you might approach the ceiling**

- Holding very large entity result sets in-process (millions of objects)
- In-process session store with many long-lived sessions
- Deeply nested template data passed to `render()`

**How to scale past 4 GB if needed**

- Split load across multiple bundle processes (each gets its own 4 GB)
- Move sessions to Redis (#CN1) — no heap usage per session
- Move cache to Redis or SQLite (#CN2) — keep the heap for request processing only

### Native addon compatibility

Gina itself is pure JavaScript and works without any changes on pointer-compressed
builds. If your bundles use native addons, check the ABI:

| ABI | Compatible | Notes |
|---|---|---|
| **N-API** | ✓ | Stable ABI, pointer-compression-aware. All new gina connectors use N-API libraries only. |
| **NAN** | ✗ | Uses raw V8 pointers — will segfault. Avoid packages that depend on `nan`. |

The Couchbase v2 connector (`core/connectors/couchbase/v2/`) uses a NAN-based
native binary and is **incompatible** with pointer-compressed Node.js. Use the
v3 or v4 connector instead — both use N-API. Gina logs a warning at startup
when `GINA_V8_POINTER_COMPRESSED=true` and the v2 connector is loaded.

---

## Session storage

The default in-memory session store is **per-process**. In a multi-pod
deployment, each pod maintains its own independent session state. When the load
balancer routes a request to a different pod than the one that created the
session, the session is not found and the user is logged out.

The fix is to move sessions to a **shared external store** that all pods can
reach — Redis is the standard choice for this.

### Redis — multi-pod

```bash
npm install ioredis
```

Add a Redis connector to your bundle's `connectors.json`:

```json title="src/api/config/connectors.json"
{
  "session": {
    "connector": "redis",
    "host"     : "redis.internal",
    "port"     : 6379,
    "password" : "${secret:REDIS_PASSWORD}",
    "tls"      : true,
    "ttl"      : 86400,
    "prefix"   : "sess:"
  }
}
```

Wire it in `bundle/index.js`:

```js title="src/api/index.js"
var myapp        = require('gina');
var lib          = myapp.lib;
var session      = require('express-session');
var SessionStore = lib.SessionStore;

myapp.onInitialize(function(event, app) {
    var RedisStore = new SessionStore(session);   // resolves the "session" entry

    app.use(session({
        secret           : process.env.SESSION_SECRET
      , resave           : false
      , saveUninitialized: false
      , store            : new RedisStore()
      , cookie           : { secure: true, maxAge: 86400000 }
    }));

    event.emit('complete', app);
});

myapp.start();
```

### K8s Secrets for credentials

Store the Redis password and session secret as K8s Secrets — never in
ConfigMaps or env vars hardcoded in the manifest:

```bash
kubectl create secret generic myproject-secrets \
  --from-literal=session-secret=$(node -e "console.log(require('crypto').randomBytes(64).toString('hex'))") \
  --from-literal=redis-password=<your-redis-password>
```

Reference them in the Pod spec:

```yaml
env:
  - name: SESSION_SECRET
    valueFrom:
      secretKeyRef:
        name: myproject-secrets
        key: session-secret
  - name: REDIS_PASSWORD
    valueFrom:
      secretKeyRef:
        name: myproject-secrets
        key: redis-password
```

This is the recommended route: `secretKeyRef` populates the environment, and
the [`${secret:KEY}` resolver](/guides/secrets) reads the environment **first**
of all its sources — so nothing else has to be configured.

A bundle may additionally declare
[`settings.secrets.file`](/guides/secrets#file-backed-secrets-settingssecretsfile),
a file tier that sits *beneath* the environment. It is aimed at
filesystem-shaped deployments and does not fit a Secret cleanly — a `Secret` is
a flat key→value map and does not layer. If you use it here, prefer a
single-entry chain and read
[Containers and Kubernetes](/guides/secrets#containers-and-kubernetes) first,
particularly the note on why a merged file should not be materialised into a
read-only mount.

### Managed Redis providers

| Provider | `host` | `tls` | Notes |
|---|---|---|---|
| **Upstash** | `*.upstash.io` | `true` | Free tier available, global replicas |
| **AWS ElastiCache** | `*.cache.amazonaws.com` | `true` | Use Cluster mode for HA |
| **GCP Cloud Memorystore** | `10.x.x.x` (VPC internal) | `false` | TLS optional, VPC peering required |
| **Azure Cache for Redis** | `*.redis.cache.windows.net` | `true` | |

For Redis Cluster mode (ElastiCache with cluster enabled):

```json
{
  "session": {
    "connector": "redis",
    "cluster"  : [
      { "host": "node1.cache.amazonaws.com", "port": 6379 },
      { "host": "node2.cache.amazonaws.com", "port": 6379 }
    ],
    "password" : "${secret:REDIS_PASSWORD}",
    "tls"      : true,
    "ttl"      : 86400
  }
}
```

### Full Deployment with Redis

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myproject-api
spec:
  replicas: 3
  template:
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: api
          image: myregistry/myproject-api:latest
          envFrom:
            - configMapRef:
                name: myproject-gina-config
          env:
            - name: SESSION_SECRET
              valueFrom:
                secretKeyRef:
                  name: myproject-secrets
                  key: session-secret
            - name: REDIS_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: myproject-secrets
                  key: redis-password
          ports:
            - containerPort: 3105
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh", "-c", "sleep 3"]
```

For the full sessions guide including SQLite (single-pod/dev), cookie options,
and controller usage see [Sessions](./sessions).
