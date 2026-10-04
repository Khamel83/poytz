# LLM-OVERVIEW — poytz
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Archived personal cloud edge infrastructure and URL redirector built on Cloudflare Workers (package name: `khamel-redirector`). Originally designed to route external domain traffic (e.g., `khamel.com/*`) to homelab services exposed via Tailscale Funnel (`https://homelab.deer-panga.ts.net`) using HTTP 307 redirects. As established by commit `830079b` and top-level `ARCHIVED.md`, this project has been archived and superseded by `khamel-tunnel` (Cloudflare Tunnel).

## Machine & Host Ownership
There is no multi-host information available; `homelab.yaml` records `runtime.production.host: unknown` (managed_by: unknown, unit: poytz), with edge execution targeting Cloudflare Workers.

## What is actually built
- **Edge Worker Handler (`src/index.js`)**: Implements an `export default { async fetch(request, env) }` request dispatcher. Static and root routing directs `/` to `handleRootProxy(request, env)` to serve the Homepage dashboard behind authentication.
- **Redirection Engine**: Maps incoming requests to `FUNNEL_BASE` (`https://homelab.deer-panga.ts.net`) using 307 redirects to preserve POST request bodies and URL query parameters.
- **Authentication & Access Control**: Enforces identity matching against `AUTHORIZED_EMAIL = 'zoheri@gmail.com'` and `USERNAME = 'khamel'`, handling OAuth redirects directly back to root.
- **KV Storage Services**: Utilizes Cloudflare Workers KV for route management, paste/text sharing, cross-device clipboard sync, and webhook payload queuing, optimized to minimize write operations within free-tier constraints.
- **APIs & Management**: Contains endpoints for dynamic route management, Home Assistant triggers (`Home API`), an admin UI, and cron tasks for health monitoring and periodic cleanup.
- **Build & Packaging**: Managed via `package.json` (`khamel-redirector` v1.0.0) and `wrangler.toml` using `wrangler ^3.0.0` for deployment and execution.
- **Project Contract**: Registered via `homelab.yaml` (schema `homelab.project/v1`, service kind, development lifecycle, standby monitoring, and `homelab-api:/observations` event sink).

## Canonical entry points
- `src/index.js`: Primary Cloudflare Worker script containing request router and core logic.
- `wrangler.toml`: Worker configuration file for Cloudflare environment, KV bindings, and deployment parameters.
- `package.json`: Project manifest defining Wrangler scripts (`deploy`, `dev`, `tail`).
- `homelab.yaml`: Homelab project contract specifying runtime, observability, and lifecycle metadata.
- `ARCHIVED.md`: Archive notice detailing the transition to `khamel-tunnel`.
- `README.md`: Project documentation explaining architectural trade-offs and routing flow.
- `OPERATIONS.md`: Runbooks and operational procedures.
