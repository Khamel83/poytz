# LLM-OVERVIEW — poytz
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
Poytz is a Cloudflare Workers-based personal cloud infrastructure, URL shortener/redirector, and OAuth authentication proxy. It routes public requests (e.g., `khamel.com/photos`) to internal homelab endpoints hosted behind Tailscale Funnel (`https://homelab.deer-panga.ts.net`).

## Machine & Host Ownership
- **Deployment Platform:** Cloudflare Workers (project name: `khamel-redirector`, host configured as `poytz` in `homelab.yaml`).
- **Destination Host:** Tailscale Funnel endpoint `https://homelab.deer-panga.ts.net`.
- No additional multi-host topology information available in local configs.

## What is actually built
- **Worker Router (`src/index.js`):** ESM default export implementing a Cloudflare Worker `fetch` handler. Handles root proxies, static routes, URL redirects, and API endpoints.
- **Homelab Contract (`homelab.yaml`):** Standard `homelab.project/v1` schema contract defining lifecycle (`development`), monitoring (`standby`), unit (`poytz`), and evidence policy (`sanitized`).
- **Configuration & Dependencies (`package.json`, `wrangler.toml`):** Managed via Wrangler devDependency (`^3.0.0`) with scripts for deploy (`wrangler deploy`), local dev (`wrangler dev`), and log tailing (`wrangler tail`).
- **Archive Status (`830079b`, `ARCHIVED.md`):** Cloudflare Tunnel migration notes present alongside current worker source.

## Canonical entry points
- `src/index.js`: Main HTTP fetch handler and router.
- `wrangler.toml`: Cloudflare Workers configuration file.
- `package.json`: NPM scripts (`deploy`, `dev`, `tail`) and package metadata (`khamel-redirector`).
- `README.md`: High-level user documentation and architecture description.
- `homelab.yaml`: Homelab project contract definition.
