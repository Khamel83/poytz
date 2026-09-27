<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=a4fa6a669e9ddfdcb112f4276b51c4417a632c2f425f214c749094ba570907d9 managed=72b280298b4919d1ddaa2e1ec80a09c5bf090d58ed52d463fc9dea6b5825cb4e -->
# LLM-OVERVIEW — poytz
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`poytz` (originally `khamel-redirector`) is a personal cloud routing and utility service built as a Cloudflare Worker. It was developed to route `khamel.com/*` traffic via HTTP 307 redirects to homelab services exposed through Tailscale Funnel (`homelab.deer-panga.ts.net`), alongside utilities such as clipboard synchronization, paste sharing, webhook ingestion, and Home Assistant trigger endpoints.

Per `ARCHIVED.md`, the service has been replaced and is archived. Primary traffic routing for `khamel.com/*` now flows through a homelab-hosted Cloudflare Tunnel (`khamel-tunnel`), `funnel-proxy` (nginx), and Authentik SSO. `homelab.yaml` classifies the project lifecycle as development with monitoring in standby state.

## Machine & Host Ownership
- **Repository checkout**: `/Volumes/2TB_SSD/GitHub/poytz` (referenced locally as `~/github/poytz`).
- **Project owner**: `homelab` (`homelab.yaml`).
- **Target runtime**: Cloudflare Workers platform serving route pattern `khamel.com/*`. In `homelab.yaml`, production host and runtime manager are marked as `unknown`, unit `poytz`, monitoring state `standby`.
- **Target upstream**: Tailscale Funnel endpoint `https://homelab.deer-panga.ts.net`. Current active routing infrastructure resides on the homelab host under `~/github/homelab/services/khamel-tunnel/` and `~/github/homelab/services/funnel-proxy/`.

## What is actually built
- **Worker application (`src/index.js`)**: A single-file Cloudflare Worker (~1,300 lines) exposing:
  - **Redirect router**: Reads route definitions from KV (`khamel:<path>`) and issues HTTP 307 redirects to destination backends, preserving subpaths and query strings.
  - **OAuth authentication**: Google OAuth 2.0 flow (`/auth/login`, `/auth/callback`, `/auth/logout`) restricted to `zoheri@gmail.com`, persisting 30-day session IDs in KV.
  - **Admin UI & management API**: Browser UI (`/admin`) and REST API (`/api/routes`, `/api/webhooks`, `/api/status`) authenticated via session cookies or `X-API-Key`.
  - **Utility endpoints**: Webhook ingestion (`/hooks/*`), cross-device clipboard sync (`/clip`), short-link text pastebin (`/paste`, `/p/*`), Home Assistant service execution (`/home/*`), and public status dashboard (`/status`).
  - **Scheduled tasks**: A cron handler running health checks and webhook cleanup (`crons = ["*/30 * * * *"]`).
- **Cloudflare KV storage bindings (`wrangler.toml`)**:
  - `ROUTES`: Route-to-target lookup entries (`khamel:<path>`).
  - `SESSIONS`: Authenticated OAuth user sessions.
  - `WEBHOOKS`: Stored webhook events and processing states.
  - `CLIPBOARD`: Cross-device clipboard text and timestamps.
  - `PASTES`: Text pastes and expiration metadata.
  - `STATUS`: Cached health check status data.
- **Project configuration**: `wrangler.toml` configuring compatibility date `2024-01-01`, route patterns, variables (`DOMAIN = "khamel.com"`), and KV bindings. Node environment depends on `wrangler` (^3.0.0).

## Canonical entry points
- `src/index.js`: Primary worker entry point defining `fetch` request routing and `scheduled` cron handlers.
- `wrangler.toml`: Cloudflare Worker runtime configuration, KV namespace bindings, cron triggers, and environment variables.
- `package.json`: Project manifests and Wrangler scripts (`npm run deploy`, `npm run dev`, `npm run tail`).
- `ARCHIVED.md`: Architecture transition notice documenting deprecation in favor of homelab `khamel-tunnel`.
- `OPERATIONS.md`: Day-to-day operational runbook for API operations, route updates, secrets management, and troubleshooting.
- `homelab.yaml`: Homelab service registry contract (`schema: homelab.project/v1`).
- `README.md`: Architecture diagram, deployment instructions, and service catalog.
<!-- janitor:end:overview -->
