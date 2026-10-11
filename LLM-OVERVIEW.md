# LLM-OVERVIEW — poytz
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

**Poytz** is a personal cloud infrastructure service built on Cloudflare Workers. It provides zero-maintenance external access to a homelab by combining Cloudflare Workers (free tier: 100k req/day) with Tailscale Funnel (free, NAT-punching) and a single nginx config on the homelab side. The project is owned by the `homelab` owner, classified as `kind: service`, `lifecycle: development`, and currently in `standby` monitoring state per `homelab.yaml`.

The repository URL is `https://github.com/Khamel83/poytz`. The npm package is named `khamel-redirector` (v1.0.0), described as a "URL shortener/redirector for Tailscale Funnel endpoints."

**Historical note:** Commit `830079b` states "Archive — replaced by khamel-tunnel Cloudflare Tunnel," indicating the project was at one point superseded by a Cloudflare Tunnel approach. However, subsequent commits (OAuth fixes, KV optimizations, root proxy handling, session index fixes) show continued active development through at least the most recent commits. The `homelab.yaml` still lists it as `lifecycle: development` with `monitoring.state: standby`.

## Machine & Host Ownership

No multi-host information is available from the status probe (disabled) or from `homelab.yaml` (which lists `runtime.production.host: unknown` and `managed_by: unknown`). The service is designed to run on Cloudflare Workers (serverless) with a Tailscale Funnel endpoint at `https://homelab.deer-panga.ts.net` as the homelab ingress. No physical or virtual machine assignment is declared in local evidence.

## What is actually built

### Core Worker (`src/index.js`)

A single Cloudflare Worker module exporting a default object with `async fetch(request, env)` as the HTTP handler. The file header declares these subsystems:

| Feature | Description |
|---------|-------------|
| URL Shortener | 307 redirects from short paths to homelab services |
| Public API | Route management endpoints |
| Webhook Receiver | Stores webhook payloads for later processing |
| Clipboard Sync | Cross-device clipboard sharing |
| Paste/Share | Short URLs for text snippets |
| Status Page | Health dashboard |
| Auth Proxy | OAuth proxy for any service |
| Home API | Home Assistant trigger endpoints |
| Cron Jobs | Health checks and cleanup tasks |

**Key constants defined at module level:**
- `AUTHORIZED_EMAIL = 'zoheri@gmail.com'` — SSO authorization gate
- `USERNAME = 'khamel'` — identity for auth
- `FUNNEL_BASE = 'https://homelab.deer-panga.ts.net'` — Tailscale Funnel base URL for homelab routing

**Routing:** The `fetch` handler parses `url.pathname` and dispatches to route-specific handlers. The root path `/` is handled by `handleRootProxy(request, env)`, which serves the Homepage dashboard at root with SSO (per commit `1a78aca`).

### Infrastructure Configuration

**`wrangler.toml`** — Cloudflare Workers deployment config (present but content not fully shown in evidence; `package.json` confirms wrangler ^3.0.0 as devDependency).

**`homelab.yaml`** — Project contract (schema `homelab.project/v1`):
- `project.id: poytz`, `project.kind: service`, `project.lifecycle: development`
- `monitoring.state: standby`
- `runtime.production.unit: poytz`
- `secrets.broker_consumer: poytz`
- `docs.index: README.md`, `docs.operations: docs/OPERATIONS.md`

**`package.json`** — npm package `khamel-redirector` v1.0.0:
- Scripts: `deploy` → `wrangler deploy`, `dev` → `wrangler dev`, `tail` → `wrangler tail`
- Only devDependency: `wrangler ^3.0.0`
- No runtime dependencies declared (Worker uses built-in APIs)

### Supporting Files

| File | Purpose |
|------|---------|
| `ARCHIVED.md` | Archive notice (project was replaced by khamel-tunnel at one point) |
| `CONTEXT.md` | Project context documentation |
| `OPERATIONS.md` | Operations runbook |
| `README.md` | Main documentation with architecture rationale |
| `docs/` | Research and session logs |
| `thoughts/PLAN.md` | Planning document |
| `thoughts/handoff` | Handoff notes |
| `src/index.js.backup` | Backup of worker source |

### Recent Development Activity (from commit log)

The last 20 commits reveal active work on:

1. **OAuth & Auth Proxy** — Callback redirect to root (`5627e03`), legacy route handling for `/` root redirect (`1092bed`), `handleRootProxy` URL handling fix (`72d1d4e`), Homepage dashboard at root with SSO (`1a78aca`)
2. **Redirect correctness** — 307 redirects to preserve POST body (`95a2a7d`), query string preservation in redirects (`a717966`)
3. **KV storage optimization** — Reduced KV writes to stay under Cloudflare free tier limits (`f3228f5`)
4. **Session management** — Duplicate header rows removed from session index (`223fba2`)
5. **Documentation** — Poytz API troubleshooting fix (`bbd6076`), "Why Poytz" section added (`8ddecab`)
6. **Janitor automation** — Branch and worktree inventory updates (recent 4 commits, all `[skip ci]`)

### Architecture Pattern

```
User → khamel.com/{path} → Cloudflare Worker (Poytz) → 307 redirect → homelab.deer-panga.ts.net/{path}/ → nginx → Immich/other services
```

The Worker acts as a smart redirector and API gateway. It does not proxy traffic itself (except for the root dashboard); it issues 307 redirects to the Tailscale Funnel endpoint, which then routes via nginx to individual homelab services.

### Data Storage

Uses Cloudflare KV (evidenced by commit `f3228f5` "reduce KV writes to stay under free tier limits"). Specific KV namespaces and data models are not fully visible in the provided source sample, but the feature list implies storage for: routes/redirects, clipboard data, pastes, webhook payloads, and session data.

### Dependencies

- **Runtime:** Cloudflare Workers platform (no npm runtime deps)
- **Dev:** `wrangler ^3.0.0` (Cloudflare Workers CLI)
- **External services:** Tailscale Funnel (`homelab.deer-panga.ts.net`), Cloudflare KV, Cloudflare Workers scheduled events (cron)
- **Auth:** OAuth (Google or similar, based on `AUTHORIZED_EMAIL` gate)

## Canonical entry points

| Entry point | Type | Purpose |
|-------------|------|---------|
| `src/index.js` → `export default { fetch() }` | Cloudflare Worker HTTP handler | Main request router — all HTTP traffic |
| `src/index.js` → `scheduled()` (implied by cron feature) | Cloudflare Worker scheduled handler | Health checks and cleanup cron jobs |
| `npm run deploy` | CLI | Deploy worker to Cloudflare (`wrangler deploy`) |
| `npm run dev` | CLI | Local development server (`wrangler dev`) |
| `npm run tail` | CLI | Stream production logs (`wrangler tail`) |
| `wrangler.toml` | Config | Worker deployment configuration |
| `homelab.yaml` | Config | Homelab project contract and metadata |
| `README.md` | Docs | Primary documentation and architecture overview |
| `OPERATIONS.md` | Docs | Operations runbook |
| `thoughts/PLAN.md` | Docs | Planning and design document |

<!-- janitor:brief-provenance
{"body_sha256": "f8c5c35089f38eb97321d4d5257338b076a2c9526e750390aa3c1c02e15c6e72", "default_branch": "master", "generated_at": "2026-10-04T13:09:34+00:00", "input_dirty": false, "input_hashes": {"LLM-OVERVIEW.md": "25b3d9ea10e515f9d5d12944f5abba60d7fc4d02fbe65d464a62f2ef6750c10a", "README.md": "1c646fcfacfa26110aecf5ee446d698a3e01fcd7e60e42e0dad7903d9dbf8648", "homelab.yaml": "016b6a29c22b606b729fdc48b0d1f667f693275d363c13f5707b6f5f9ab8bf84", "package.json": "33bffdb0f49f8455b1bf07c3c9e826acc4edc9cc25f576015921d06b9b18416e", "src/index.js": "e9e0a11e93c8e92b67add47726aca46916bf5a8d93135f6da423bcefefe78cbb"}, "lifecycle": "archived", "observed_default_branch_sha": "50e05ee80bb87d744da0906e344512f6ad98b17c", "origin_repository": "Khamel83/poytz", "prompt_sha256": "f937bf53e47815a1fa1240894fe2a4f1de9f23e19a7fa1a87070d69436b444c8", "repository": "Khamel83/poytz", "repository_id": "R_kgDOQxhNFA", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T13:08:43+00:00", "source_sha": "9d1750358970c7293c324b3f59c26a7266d0e031", "source_status": "local_commit", "visibility": "public"}
-->
