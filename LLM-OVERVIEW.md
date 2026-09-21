# LLM-OVERVIEW — poytz
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Poytz (packaged as `khamel-redirector` in `package.json`) is a serverless personal cloud gateway and HTTP redirector implemented as a Cloudflare Worker (`src/index.js`). It routes public vanity paths (`khamel.com/<service>`) to homelab services exposed via a Tailscale Funnel endpoint (`https://homelab.deer-panga.ts.net`) using HTTP 307 redirects to preserve request methods and POST payloads without requiring port forwarding, dynamic DNS, or public SSL certificates. Repository records (`ARCHIVED.md`, commit `830079b`) note that the project has been archived and superseded by `khamel-tunnel` (Cloudflare Tunnel); `homelab.yaml` records its project status with lifecycle `development` under `standby` monitoring.

## Machine & Host Ownership
No multi-host information available; `homelab.yaml` records production host as `unknown` (`managed_by: unknown`, `unit: poytz`), and code configurations indicate deployment strictly as a serverless Cloudflare Worker proxying to the Tailscale Funnel host `homelab.deer-panga.ts.net`.

## What is actually built
- **Core Edge Router & Proxy (`src/index.js`, `src/index.js.backup`)**:
  - Cloudflare Worker exporting an ES module `fetch(request, env)` handler that dispatches based on incoming URL pathname.
  - Pinned backend target `FUNNEL_BASE = 'https://homelab.deer-panga.ts.net'`.
  - Pinned identity parameters: `AUTHORIZED_EMAIL = 'zoheri@gmail.com'` and `USERNAME = 'khamel'`.
  - Root route (`/`) handling via `handleRootProxy(request, env)`, serving the Homepage dashboard behind an integrated OAuth SSO authentication proxy (redirecting OAuth callbacks to `/`).
- **HTTP 307 Redirect Engine**:
  - Maps incoming paths to upstream Funnel endpoints while preserving HTTP methods (crucial for preserving POST bodies, e.g., Immich photo sync) and query string parameters (`a717966`, `95a2a7d`).
- **Integrated Worker Subsystems & KV Services (`src/index.js`)**:
  - **Public / Route Management API**: Programmatic manipulation and query of dynamic redirect paths.
  - **Webhook Receiver**: Collects, stores, and queues incoming external payloads in Cloudflare Workers KV for later processing.
  - **Clipboard Sync**: Cross-device text synchronization mechanism backed by KV.
  - **Paste / Text Sharing Service**: Generates short URLs pointing to stored text snippets.
  - **Status Page & Health Checks**: Health monitoring dashboard for upstream homelab services.
  - **Home Assistant API (`Home API`)**: Triggers and automation endpoints interfacing with home automation.
  - **Scheduled Cron Tasks**: Cloudflare Worker scheduled triggers for routine upstream health probes and KV state/retention cleanup, throttled to conform to KV free tier write quotas (`f3228f5`).
- **Homelab Contract Schema (`homelab.yaml`)**:
  - Conforms to `homelab.project/v1` specification.
  - Registers project `poytz` (kind: `service`, owner: `homelab`, lifecycle: `development`, monitoring state: `standby`).
  - Runtime defined as `production` on host `unknown`, unit `poytz`.
  - Observability telemetry event sink configured to `homelab-api:/observations` with `sanitized` evidence policy; secret broker consumer designated as `poytz`.
- **Packaging and Tooling (`package.json`, `wrangler.toml`)**:
  - Node package `khamel-redirector` (v1.0.0) with devDependency `wrangler` (`^3.0.0`).
  - NPM execution scripts: `deploy` (`wrangler deploy`), `dev` (`wrangler dev`), and `tail` (`wrangler tail`).

## Canonical entry points
- `src/index.js`: Primary Cloudflare Worker runtime entry point implementing `fetch(request, env)` and route handlers.
- `src/index.js.backup`: Preserved backup snapshot of worker runtime source.
- `wrangler.toml`: Cloudflare Workers deployment configuration defining routing, bindings, and KV namespaces.
- `homelab.yaml`: Project metadata contract defining ownership, runtime unit, observability sink, and documentation pointers.
- `package.json`: Project manifest defining dependencies (`wrangler`) and operations (`deploy`, `dev`, `tail`).
- `README.md`: Primary architectural documentation detailing the Tailscale Funnel / Cloudflare Worker integration model.
- `OPERATIONS.md` / `docs/OPERATIONS.md`: Operational guides, troubleshooting, and API repair documentation.
- `ARCHIVED.md`: Archive and deprecation statement referencing replacement by `khamel-tunnel`.
- `CONTEXT.md`: High-level operational and contextual project notes.
- `thoughts/PLAN.md`: Historical implementation plans, architecture milestones, and developer handoffs.
