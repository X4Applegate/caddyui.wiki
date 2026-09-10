# Advanced Routes

For anything the proxy-host and redirection forms cannot express (custom matchers such as `@nightowl client_ip 192.168.1.0/24`, layer-4 proxies, template responses, `respond` blocks on odd ports) you paste raw Caddy configuration. CaddyUI imports it into its generated HTTP servers verbatim.

**Create menu → Advanced route** or **Advanced → New advanced route** (`/raw-routes/new`).

## Two ways to write one

- **Caddyfile** — paste a site block. CaddyUI runs it through Caddy's `/adapt` endpoint on save and stores both the source and the resulting JSON. The site address is captured automatically.
- **JSON** — write the route object(s) directly. Routes are placed under `apps.http.servers.<server>.routes`.

**Validate** asks Caddy whether it accepts the snippet before you commit. Every save is syntax-checked; if Caddy rejects it the error shows inline and the old config stays live.

## Fields

| Field | Meaning |
|---|---|
| Label | Name in lists and logs. |
| Listen on | Port(s) for the route. A block written as `:7070 { … }` fills this in automatically and gets its own Caddy server (`caddyui_listen_7070`), so the listener really opens on 7070. Routes sharing a port share a server; stale servers are removed when a port changes or the route is deleted. `80` and `443` always mean CaddyUI's normal listeners. |
| Enabled | Toggle without deleting. |
| Certificate | Auto TLS (the route's host matchers are listed on the Certificates page like any other, since v2.36.2) or a custom certificate. |
| Force SSL, Block common exploits | Same helpers as proxy hosts. |
| Managed DNS | Provider profile and zone; A records are created for the route's hostnames. |
| Node-local | Marks a route whose upstream only resolves on this node; it is then excluded from fleet sync and **Also deploy to** and counted instead of silently dropped. |
| Also deploy to | Create the same route on other servers. |
| Owner | Admins can reassign. |

## Things to know

- Advanced routes are not linked to the proxy-host list. Middleware CaddyUI adds to proxy hosts (branded error pages, security headers, CrowdSec) is applied to advanced routes only where the changelog says so; you are responsible for the rest of the block.
- Pasting a block on a custom port that looks like a plain reverse proxy (`example.com:7070 { reverse_proxy … }`) keeps it an advanced route rather than auto-classifying it into a proxy host, which has no notion of a port.
- **Re-classify** on the list page re-runs the classifier on routes created by older imports and moves plain proxies and redirects into their proper tables.
- Validation before save includes the extra listeners, so a port conflict is refused at save time instead of breaking the next sync.
- To see what the whole live config looks like, open **Caddy Config** (`/caddy-config`) in the sidebar. It is read-only.
