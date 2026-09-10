# REST API

CaddyUI exposes a versioned JSON API under `/api/v1`. The in-app reference is at **Developer → API reference** (`/api/docs`) and tokens are created under **Developer → API tokens** (`/api-tokens`).

## Authentication

Every endpoint accepts either the browser session cookie or an `Authorization: Bearer <token>` header. Tokens are shown exactly once at creation and can be revoked from the API tokens page. Requests without a valid credential get `401 Unauthorized`.

| Scope | Allows |
|---|---|
| **Read-only** | `GET` and `HEAD` only. |
| **Proxy write** | Writes to `/api/v1/proxy-hosts…`, reads everywhere else. |
| **Full access** | Every write the token owner's user account may perform. |

A token never exceeds its owner's role: a `user`-role token sees and edits only that user's resources. For agents and MCP automation create a dedicated user and the narrowest scope that fits. Writes that reach Caddy trigger a sync exactly like a form save, and the same validation applies.

Resources are scoped to the **currently selected server** of the session or token owner.

## Caddy Fleet

`GET /api/v1/servers` — every configured Caddy environment: `id`, `name`, `admin_url`, `type` (`managed` / `external`), `status`, `version`, `tags`, `last_contact_at`. Read-only, available to every role. Never includes admin usernames, passwords or public IPs.

## Proxy hosts

| Method and path | Purpose |
|---|---|
| `GET /api/v1/proxy-hosts` | List for the current server. |
| `GET /api/v1/proxy-hosts/{id}` | One host. |
| `POST /api/v1/proxy-hosts` | Create; returns `201` with the object and its `id`. |
| `PUT /api/v1/proxy-hosts/{id}` | Update. Send only the fields to change; omitted fields keep their values. |
| `DELETE /api/v1/proxy-hosts/{id}` | Delete; the Caddy route is removed on the next sync. `204`. |
| `POST /api/v1/proxy-hosts/{id}/toggle` | Enable / disable. |
| `POST /api/v1/proxy-hosts/{id}/maintenance` | Maintenance mode on / off. |

Create body:

```json
{
  "domains": "app.example.com",
  "forward_scheme": "http",
  "forward_host": "192.168.1.10",
  "forward_port": 3000,
  "ssl_enabled": true,
  "ssl_forced": false,
  "http2_support": true,
  "websocket_support": true,
  "enabled": true,
  "compression_enabled": false,
  "cors_enabled": false,
  "cors_origins": "*",
  "block_common_exploits": false,
  "security_headers_enabled": false,
  "certificate_id": 0,
  "tags": "",
  "notes": ""
}
```

Responses carry the same fields plus `id`, `maintenance_mode`, `owner_email`, `created_at` and `updated_at`.

## Redirection hosts

`GET`, `POST` on `/api/v1/redirection-hosts`; `GET`, `PUT`, `DELETE` on `/api/v1/redirection-hosts/{id}`; `POST …/{id}/toggle`.

```json
{
  "domains": "old.example.com",
  "forward_scheme": "https",
  "forward_domain": "new.example.com",
  "forward_http_code": 301,
  "preserve_path": true,
  "ssl_enabled": false,
  "enabled": true
}
```

## Advanced routes

`GET`, `POST` on `/api/v1/raw-routes`; `GET`, `PUT`, `DELETE` on `/api/v1/raw-routes/{id}`; `POST …/{id}/toggle`. Create body:

```json
{
  "label": "healthz on 7070",
  "json_data": "{\"match\":[{\"path\":[\"/healthz\"]}],\"handle\":[{\"handler\":\"static_response\",\"status_code\":200}]}",
  "caddyfile_src": "",
  "enabled": true,
  "certificate_id": 0,
  "force_ssl": false,
  "block_common_exploits": false,
  "listen": ":7070"
}
```

`json_data` is required and holds the Caddy route JSON as a string. `listen` takes one or more ports (`":7070"` or `":7070, :7071"`); blank means the standard listeners.

## Certificates

`GET`, `POST` on `/api/v1/certificates`; `GET`, `PUT`, `DELETE` on `/api/v1/certificates/{id}`. Create body:

```json
{
  "name": "wildcard example.com",
  "domains": "*.example.com",
  "source": "pem",
  "cert_pem": "-----BEGIN CERTIFICATE-----…",
  "key_pem": "-----BEGIN PRIVATE KEY-----…",
  "cert_path": "",
  "key_path": "",
  "dns_provider": "",
  "dns_profile_id": ""
}
```

`source` is `pem` (default), `path` (with `cert_path` / `key_path` inside the Caddy container) or `managed` (with `dns_provider` and `dns_profile_id` for DNS-01). Private keys are never returned by `GET`.

## Errors

Errors are JSON: `{"error": "message"}` with `400` for a bad body, `401` without credentials, `403` for a scope or ownership violation, `404` for a missing id, `500` when the database refuses. A change Caddy rejects surfaces the same explanation the form would show.

## Example

```bash
curl -s -H "Authorization: Bearer caddyui_tok_…" https://caddy.example.com/api/v1/proxy-hosts | jq '.[].domains'
```
