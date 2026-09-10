# Configuration

Almost everything is configured in the web UI under [[Settings]]. The environment variables below only tell the process where its database, listener and Caddy are.

## Environment variables

| Variable | Default | Description |
|---|---|---|
| `CADDY_ADMIN_URL` | `http://caddy:2019` | Caddy admin API of the bootstrap server. Creates the first Caddy Fleet entry on first start. Accepts `http://`, `https://` and `unix:///path/to.sock`. |
| `CADDY_ADMIN_USER` / `CADDY_ADMIN_PASS` | unset | HTTP Basic Auth credentials when the admin API sits behind a reverse proxy. Also settable per server in Caddy Fleet. |
| `CADDYUI_LISTEN` | `:8080` | HTTP listen address of the UI. |
| `CADDYUI_DB_DRIVER` | `sqlite` | `sqlite` or `mariadb`. |
| `CADDYUI_DB` | `/data/caddyui.db` | SQLite database path. |
| `CADDYUI_DB_DSN` | unset | MariaDB DSN, required when the driver is `mariadb`. Never logged. |
| `CADDYUI_INGEST_LISTEN` | `:9019` | TCP listener that receives Caddy's structured logs for visitor analytics, certificate lifecycle status and Server Logs. Set to an empty string to disable all three. Never publish it to the internet. |
| `CADDYFILE_PATH` | `/etc/caddy/Caddyfile` | Optional. If you mount Caddy's Caddyfile here read-only, the paste-import page can auto-load its snippet definitions. |
| `CADDYUI_SYNC_ON_START` | unset | `1` pushes the database state to Caddy on every start-up, so a restart rehydrates routes from CaddyUI. Safe: the sync bails out while the database is empty, so a first boot never wipes an existing Caddyfile. |
| `CADDYUI_CSP` | unset | Escape hatch that replaces the Content-Security-Policy CaddyUI sends on its own pages, for example when a browser extension you rely on is blocked. |
| `CADDY_VERSION` | unset | Fallback version string shown for a node whose admin API root is unavailable. |
| `TZ` | `UTC` | IANA timezone for log timestamps and server-side dates. Settings → General → Timezone overrides it when set. Pair it with the Caddy container so timestamps line up. |
| `SQLITE_TMPDIR` | `/data` in the image | Working directory for SQLite's VACUUM (**Reclaim space**). The scratch image has no `/tmp`, so the Dockerfile sets this for you. |

## First run

1. Open the UI on your configured port. While the database is empty, `/setup` shows the account wizard: create the first administrator.
2. You land in **Getting Started**, a readiness guide that reads the real state of the selected environment rather than a one-time checklist. It stays available afterwards as an operational review.
3. Verify the bootstrap Caddy connection created from `CADDY_ADMIN_URL`. The page shows the admin URL, connection state and Caddy version.
4. Enable TOTP on the administrator account and save the recovery codes before putting CaddyUI on a shared or internet-reachable network.
5. Optionally save a DNS provider profile. DNS automation is only needed for managed A records, DNS-01 and wildcard certificates; ordinary HTTP-01 proxy hosts do not need it, and the guide reaches 100% without it.
6. **Publish a service**: Hostname → Upstream → Policy → Review. See [[Proxy Hosts]].

Additional Caddy servers are added under **Administration → Caddy Fleet** ([[Caddy Fleet]]).

## Timezone

Set `TZ` on both containers, or pick a zone under **Settings → General → Timezone**. The database value wins over the environment variable. Dates on Server Logs, Live Traffic, Analytics and the Activity log are rendered in that zone.

## File permissions

The container runs as uid `10001`. Named volumes need nothing. A bind-mounted data directory must be writable by that uid:

```bash
sudo chown -R 10001:10001 /path/to/caddyui_data
```

and, if your platform sets a different user, add `user: "10001:10001"` to the Compose service. A read-only data directory shows up as `attempt to write a readonly database` (see [[Troubleshooting]]).

## Mounts you may want later

All optional; the repository compose file carries commented examples.

| Mount | Why |
|---|---|
| `./Caddyfile:/etc/caddy/Caddyfile:ro` | Snippet definitions for paste import. |
| `/certs:/certs:ro` (same path as in the Caddy container) | Lets CaddyUI read file-path certificates directly instead of relying on the live TLS probe. See [[Certificates]]. |
| `caddy_data:/caddy-data:ro` | Caddy's data volume, needed for **Export to a directory** on managed certificates. Enter `/caddy-data` as the server's **Data directory** in Caddy Fleet. |
| `./exports:/exports` | A writable directory the consuming service (a mail server, say) also mounts, for exported certificates. |

## Reverse-proxying CaddyUI itself

CaddyUI is safe to expose over HTTPS behind Caddy, and Caddy can proxy to it like any other upstream (`http://caddyui:8080`). Turn on 2FA, consider a login CAPTCHA and the admin IP allowlist under **Settings → Security**, and set **Trusted proxy IPs** so login-attempt limits and the allowlist see the real client address. The admin API on port 2019 must stay private regardless.
