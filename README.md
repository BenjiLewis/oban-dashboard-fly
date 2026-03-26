# Deploying Oban Web Dashboard on Fly.io

A standalone [Oban Web](https://hexdocs.pm/oban_web/standalone.html) dashboard deployed on Fly.io with Fly.io Managed Postgres (MPG). Built to monitor an [oban-py](https://github.com/sorentwo/oban-py) system, but works with any Oban-compatible job queue.

## Overview

This repo contains a ready-to-deploy Elixir app that runs the Oban Web dashboard as a standalone service. It connects to your existing Postgres database (where Oban stores its job tables) and gives you a live UI for monitoring queues, jobs, and metrics.

The dashboard is deployed as a custom Docker build via Fly's remote builder. At the time of writing, the pre-built `ghcr.io/oban-bg/oban-dash` image does not support Fly.io MPG out of the box (see [Why a Custom Build?](#why-a-custom-build) below). These fixes have been proposed upstream and may eventually be merged into the official image, at which point you could switch to the pre-built image and skip the custom Dockerfile entirely.

## Quick Start

### Prerequisites

- [Fly CLI](https://fly.io/docs/hands-on/install-flyctl/) installed and authenticated
- A Fly.io Managed Postgres cluster with your Oban tables
- An [Oban Web license](https://oban.pro)

### 1. Clone and Configure

```bash
git clone <this-repo>
cd oban-dash-flyio
```

Edit `fly.toml`:

| Setting | What to Change |
|---|---|
| `app` | Your Fly app name |
| `primary_region` | Your preferred region (e.g. `iad`, `lhr`) |
| `HOST` | Your app's public hostname (e.g. `your-app.fly.dev`) |
| `OBAN_PREFIX` | The schema/prefix where your Oban tables live (default: `public`) |

### 2. Create the App and Set Secrets

```bash
fly apps create your-app-name

fly secrets set \
  DATABASE_URL="postgresql://user:pass@direct.<cluster>.flympg.net/your-db" \
  BASIC_AUTH_USER="admin" \
  BASIC_AUTH_PASS="your-secure-password" \
  -a your-app-name
```

**Important:** Use the **direct** connection URL, not PgBouncer. The dashboard uses `Oban.Notifiers.Postgres` which requires `LISTEN/NOTIFY` — PgBouncer in transaction mode does not support this.

### 3. Deploy

```bash
# Without Oban Pro:
fly deploy

# With Oban Pro (uses Smart engine):
fly deploy --build-secret OBAN_LICENSE_KEY=your-license-key
```

### 4. Verify

```bash
fly logs -a your-app-name
curl https://your-app-name.fly.dev/health
open https://your-app-name.fly.dev/oban
```

## Customisation

### Oban Table Prefix

If your Oban tables live in a non-default schema (common with oban-py), set the `OBAN_PREFIX` env var in `fly.toml`:

```toml
[env]
  OBAN_PREFIX = 'my_schema'
```

### Read-Only Mode

To prevent the dashboard from modifying jobs (cancel, retry, etc.):

```bash
fly secrets set OBAN_READ_ONLY=true -a your-app-name
```

### Basic Auth

Authentication is controlled via secrets. If `BASIC_AUTH_USER` and `BASIC_AUTH_PASS` are both set, the dashboard requires HTTP Basic Auth. If either is unset, auth is disabled.

### Oban Pro

The build conditionally includes `oban_pro` if the `OBAN_LICENSE_KEY` build secret is provided. With Pro, the dashboard uses `Oban.Pro.Engines.Smart` for enhanced metrics. Without it, it falls back to `Oban.Engines.Basic`.

### Machine Sizing

The default `fly.toml` uses a minimal shared CPU with 256MB RAM and auto-suspend enabled — the dashboard will spin down when idle and wake on the next request. Adjust the `[[vm]]` section if you need more resources:

```toml
[[vm]]
  cpu_kind = "shared"
  cpus = 1
  memory = 256
```

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `DATABASE_URL` | Yes | — | Postgres connection string (use direct URL, not PgBouncer) |
| `BASIC_AUTH_USER` | No | — | Basic auth username (auth disabled if unset) |
| `BASIC_AUTH_PASS` | No | — | Basic auth password (auth disabled if unset) |
| `OBAN_PREFIX` | No | `public` | Oban table prefix/schema |
| `OBAN_READ_ONLY` | No | `false` | Set `true` for read-only mode |
| `HOST` | No | `localhost` | Public hostname for LiveView WebSocket origin |
| `ECTO_IPV6` | No | `false` | Set `true` for IPv6 sockets (required on Fly) |
| `PORT` | No | `4000` | HTTP port |
| `POOL_SIZE` | No | `5` | Database connection pool size |
| `LOG_LEVEL` | No | `info` | Erlang logger level |
| `OBAN_LICENSE_KEY` | No | — | Oban Pro license key (build-time only, via `--build-secret`) |

## File Structure

```
.
├── Dockerfile          # Multi-stage build with Fly.io workarounds
├── fly.toml            # Fly.io deployment config
├── mix.exs             # Dependencies (oban, oban_web, phoenix, etc.)
├── mix.lock            # Locked dependency versions
├── config/
│   ├── config.exs      # Compile-time config
│   └── runtime.exs     # Runtime config (DB, auth, endpoint)
├── lib/
│   └── oban_dash.ex    # All application modules
└── rel/
    └── env.sh.eex      # Release boot script (sets ERL_INETRC)
```

## Why a Custom Build?

The pre-built `ghcr.io/oban-bg/oban-dash` image doesn't work with Fly.io Managed Postgres due to several issues. These workarounds are baked into this custom build and have been proposed upstream — if merged, the pre-built image would work on Fly.io without any of this.

### BEAM DNS Cannot Resolve Fly Internal Hostnames

Fly MPG uses internal hostnames like `direct.<cluster>.flympg.net` that resolve through Fly's internal DNS (`/etc/resolv.conf`). The BEAM VM uses its own DNS resolver that ignores `/etc/resolv.conf`, causing `:nxdomain` errors.

**Fix:** An `inetrc` file with `{lookup, [native]}.` forces the BEAM to use the OS resolver. This is baked into the Docker image at `/app/inetrc`, and `ERL_INETRC` is set via `rel/env.sh.eex` (the critical one — it runs before BEAM starts), `fly.toml`, and the Dockerfile.

### Fly Internal Network is IPv6-Only

Fly's internal network uses IPv6. Postgrex defaults to IPv4, so connections fail after DNS resolves.

**Fix:** `ECTO_IPV6=true` adds `socket_options: [:inet6]` to the Repo config. `ERL_AFLAGS="-proto_dist inet6_tcp"` is also set in `fly.toml`.

### Phoenix LiveView Origin Check

The pre-built image defaults LiveView's host to `localhost`, causing WebSocket origin checks to reject connections from your actual domain.

**Fix:** The `HOST` env var configures the endpoint URL host, and `check_origin: false` is set in `runtime.exs`.

## Known Issues

- **Crons tab crashes** on `oban_web 2.12.1` with `FunctionClauseError` in `Oban.Web.CronQuery.crontab_history/2` when no cron plugins are configured. This dashboard doesn't run cron jobs — the function receives `nil` where it expects a list. This appears to be an upstream bug.
