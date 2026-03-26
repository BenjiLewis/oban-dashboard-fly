# Oban Web Dashboard on Fly.io (Custom Docker Build)

A standalone [Oban Web](https://hexdocs.pm/oban_web/standalone.html) dashboard deployed on Fly.io using a custom Dockerfile instead of the pre-built `ghcr.io/oban-bg/oban-dash` image.

## Why a Custom Build?

The pre-built `ghcr.io/oban-bg/oban-dash` image does not work with **Fly.io Managed Postgres (MPG)** due to two issues in the BEAM VM:

### Problem 1: BEAM DNS Cannot Resolve Fly Internal Hostnames

Fly MPG uses internal hostnames like `direct.<cluster>.flympg.net` that are only resolvable through Fly's internal DNS (via `/etc/resolv.conf`). However, the BEAM VM uses its own built-in DNS resolver that **ignores `/etc/resolv.conf`**, resulting in `:nxdomain` errors:

```
tcp connect (direct.<cluster>.flympg.net:5432): non-existing domain - :nxdomain
```

**Workaround:** Create an [inetrc file](https://www.erlang.org/doc/apps/erts/inet_cfg.html) that forces the BEAM to use the OS native DNS resolver:

```erlang
{lookup, [native]}.
```

This file is baked into the Docker image at `/app/inetrc`, and the `ERL_INETRC` environment variable is set in three places to ensure the BEAM reads it at boot:

1. **Dockerfile** — `ENV ERL_INETRC=/app/inetrc` (base layer)
2. **`rel/env.sh.eex`** — `export ERL_INETRC="/app/inetrc"` (Elixir release boot script — this is the one that actually works reliably)
3. **`fly.toml` `[env]`** — `ERL_INETRC = "/app/inetrc"` (belt and suspenders)

The `rel/env.sh.eex` is the critical one. The Elixir release boot process sources this script before starting the BEAM VM, ensuring `ERL_INETRC` is set before the VM's inet configuration is initialized. Setting it only as a Docker `ENV` or Fly `[env]` was not sufficient in our testing — the BEAM appeared to initialize its inet subsystem before those variables were propagated.

### Problem 2: Fly Internal Network is IPv6-Only

Fly's internal network (where MPG lives) uses IPv6. Postgrex/Ecto defaults to IPv4 sockets, so connections fail even after DNS resolves correctly.

**Workaround:** Add `socket_options: [:inet6]` to the Repo config, controlled by the `ECTO_IPV6` environment variable:

```elixir
# config/runtime.exs
ecto_ipv6? = System.get_env("ECTO_IPV6", "false") == "true"

config :oban_dash, ObanDash.Repo,
  url: System.fetch_env!("DATABASE_URL"),
  socket_options: if(ecto_ipv6?, do: [:inet6], else: [])
```

Also set in `fly.toml`:
```toml
ERL_AFLAGS = "-proto_dist inet6_tcp"
```

### Problem 3: Phoenix LiveView Origin Check Fails

The Oban Web dashboard uses Phoenix LiveView, which validates WebSocket origins against the configured host. The pre-built image defaults to `localhost`, causing all LiveView navigation to fail with:

```
Could not check origin for Phoenix.Socket transport.
Origin of the request: https://your-app.fly.dev
```

**Workaround:** Set the `HOST` environment variable and disable strict origin checking:

```elixir
# config/runtime.exs
config :oban_dash, ObanDash.Endpoint,
  url: [host: System.get_env("HOST", "localhost"), scheme: "https", port: 443],
  check_origin: false
```

### Problem 4: Pre-built Image is amd64 Only (for Fly)

When using `[build] image = ...` in `fly.toml`, Fly validates the image against `amd64` architecture regardless of `guest_arch` settings. Building from a Dockerfile using Fly's remote builder avoids this issue entirely.

## Deployment

### Prerequisites

- [Fly CLI](https://fly.io/docs/hands-on/install-flyctl/) installed and authenticated
- A Fly.io Managed Postgres cluster
- An [Oban Web license](https://oban.pro)

### 1. Create the Fly App

```bash
fly apps create your-app-name
```

### 2. Update `fly.toml`

Edit `fly.toml` and replace:
- `your-app-name` with your Fly app name
- `your-app-name.fly.dev` with your app's hostname
- `iad` with your preferred region

### 3. Set Secrets

```bash
fly secrets set \
  DATABASE_URL="postgresql://user:pass@direct.<cluster>.flympg.net/your-db" \
  BASIC_AUTH_USER="admin" \
  BASIC_AUTH_PASS="your-secure-password" \
  -a your-app-name
```

**Important:** Use the **direct** connection URL (not the PgBouncer URL). The dashboard uses `Oban.Notifiers.Postgres` which requires `LISTEN/NOTIFY`, and PgBouncer in transaction mode does not support this.

### 4. Deploy

```bash
# Without Oban Pro (uses Oban.Engines.Basic):
fly deploy

# With Oban Pro (uses Oban.Pro.Engines.Smart):
fly deploy --build-secret OBAN_LICENSE_KEY=your-license-key
```

### 5. Verify

```bash
# Check logs for successful DB connection (no nxdomain errors)
fly logs -a your-app-name

# Health check
curl https://your-app-name.fly.dev/health

# Dashboard (will prompt for basic auth)
open https://your-app-name.fly.dev/oban
```

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `DATABASE_URL` | Yes | — | Postgres connection string (use direct URL, not PgBouncer) |
| `BASIC_AUTH_USER` | No | — | Basic auth username (auth disabled if unset) |
| `BASIC_AUTH_PASS` | No | — | Basic auth password (auth disabled if unset) |
| `OBAN_PREFIX` | No | `public` | Oban table prefix |
| `OBAN_READ_ONLY` | No | `false` | Set to `true` for read-only mode |
| `PORT` | No | `4000` | HTTP port |
| `HOST` | No | `localhost` | Public hostname for LiveView WebSocket origin |
| `ECTO_IPV6` | No | `false` | Set to `true` for IPv6 socket connections (required on Fly) |
| `POOL_SIZE` | No | `5` | Database connection pool size |
| `LOG_LEVEL` | No | `info` | Erlang logger level |
| `OBAN_LICENSE_KEY` | No | — | Oban Pro license key (build-time only, passed via `--build-secret`) |

## Known Issues

- **Crons tab crashes** on `oban_web 2.12.1` with `FunctionClauseError` in `Oban.Web.CronQuery.crontab_history/2` when no cron plugins are configured. This is a standalone-mode dashboard that doesn't run cron jobs — the function receives `nil` where it expects a list. This appears to be an upstream bug in oban_web.

## File Structure

```
.
├── Dockerfile          # Multi-stage build with inetrc workaround
├── fly.toml            # Fly.io deployment config
├── mix.exs             # Dependencies (oban, oban_web, phoenix, etc.)
├── mix.lock            # Locked dependency versions
├── config/
│   ├── config.exs      # Compile-time config (Phoenix, logging)
│   └── runtime.exs     # Runtime config (DB, auth, endpoint)
├── lib/
│   └── oban_dash.ex    # All application modules (single file)
└── rel/
    └── env.sh.eex      # Release boot script (sets ERL_INETRC)
```

## What Would Fix This Upstream

If the pre-built `ghcr.io/oban-bg/oban-dash` image included:

1. An inetrc file with `{lookup, [native]}.` and `ERL_INETRC` set in the release's `env.sh`
2. Support for `ECTO_IPV6=true` to set `socket_options: [:inet6]` on the Repo
3. Support for a `HOST` env var (or `PHX_HOST`) to configure the endpoint's URL host
4. `check_origin: false` or configurable origin checking on the endpoint

...then the pre-built image would work on Fly.io MPG without a custom Dockerfile.
