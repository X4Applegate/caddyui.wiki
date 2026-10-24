# CaddyUI Wiki

CaddyUI is a self-hosted web interface for [Caddy](https://caddyserver.com). Instead of editing a `Caddyfile` by hand you manage reverse-proxy hosts, redirections, certificates, DNS records and advanced routes through a browser, and every change is pushed to Caddy's admin API immediately. No restarts, no config files to re-read.

![Dashboard](https://raw.githubusercontent.com/X4Applegate/caddyui/main/docs/screenshots/dashboard.png)

**Who it is for:** home-lab users, small teams and anyone running one to twenty Caddy servers who wants a faster workflow than editing configuration files.

## Start here

1. [[Installation]] — Docker Compose (recommended), plain `docker run`, MariaDB, a systemd binary install, and edge-only "agent mode" nodes.
2. [[Configuration]] — environment variables, the first-run wizard, timezone, file permissions.
3. [[Proxy Hosts]] — publish your first service, then learn how the form maps to a Caddyfile.
4. [[Docker Networking]] — read this before your first `502 Bad Gateway`.

## Reference

| Page | What it covers |
|---|---|
| [[Settings]] | The eight Settings pages and what every field does |
| [[Proxy Hosts]] | Publish wizard, the full editor, Caddyfile ↔ form mapping, Advanced config, monitoring, expectations, maintenance mode |
| [[Redirections]] | Hostname redirects, status codes, path rules, sunset dates |
| [[Advanced Routes]] | Raw Caddyfile or JSON routes, custom listen ports, validation |
| [[Certificates]] | Auto TLS, managed DNS-01 wildcards, PEM and file-path certificates, live TLS probe, export to a directory, fleet sync |
| [[DNS Providers]] | Cloudflare, Porkbun, Namecheap, GoDaddy, DigitalOcean, Hetzner, Amazon Route 53, Gandi |
| [[Caddy Fleet]] | Managing several Caddy servers, connection options, Sync configuration, Also deploy to, automatic deployment targets, node-local resources, sync holds and failed syncs |
| [[Observability]] | Visitor analytics and retention, Live Traffic, Server Logs, file access logs, Prometheus metrics, CrowdSec, health checks, Activity log |
| [[Security and Users]] | Roles, ownership, groups, 2FA, CAPTCHA, sessions, allowlists, built-in hardening, keeping the admin API private |
| [[Snapshots and Backup]] | Config snapshots, restore, diff, database backup on SQLite and MariaDB |
| [[Import and Export]] | Import from a running Caddy, paste a Caddyfile, export Caddyfile and JSON |
| [[AI Assistant]] | Bring-your-own-backend chat assistant and tool-calling auto-fill |
| [[REST API]] | `/api/v1` endpoints, API tokens and scopes |
| [[Troubleshooting]] | FAQ: certificates, 502s, locked databases, slow pages, exposing CaddyUI safely |
| [[Development and Releases]] | Building from source, tests, CI, pull-request reviews, the release process |

## Links

- Source: https://github.com/X4Applegate/caddyui
- Docker Hub: https://hub.docker.com/r/applegater/caddyui
- Changelog: https://github.com/X4Applegate/caddyui/blob/main/CHANGELOG.md
- Issues: https://github.com/X4Applegate/caddyui/issues
- Discussions: https://github.com/X4Applegate/caddyui/discussions

The in-app guide (sidebar → **Docs**) covers the same ground as this wiki and is always in step with the version you are running. Include your CaddyUI version (shown in the sidebar) when opening an issue.
