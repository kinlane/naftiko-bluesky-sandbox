# Naftiko Bluesky Sandbox

One-click container deploy of a Naftiko Framework capability that wraps the Bluesky Social API. Backed by mocks at [mocks.naftiko.net](https://mocks.naftiko.net) — no upstream credentials required.

## Run it

[![Run in Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/naftiko/bluesky-sandbox)
[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/naftiko/bluesky-sandbox)
[![Run on Google Cloud](https://deploy.cloud.run/button.svg)](https://deploy.cloud.run/?git_repo=https://github.com/naftiko/bluesky-sandbox)
[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template?template=https://github.com/naftiko/bluesky-sandbox)
[![Run on Replit](https://replit.com/badge/github/naftiko/bluesky-sandbox)](https://replit.com/github/naftiko/bluesky-sandbox)

The Cloudflare button gives you the full three-protocol surface (MCP + REST + SKILL) via the bundled Worker proxy. The other four buttons expose the MCP server on port 3001 directly. See **[Per-platform behavior](#per-platform-behavior)** below.

## What this deploys

| Adapter | Path | Namespace | Tools / resources |
|---|---|---|---|
| MCP | `POST /mcp` | `bluesky-sandbox-tools` | 5 starter tools — `get-profile`, `search-actors`, `get-author-feed`, `get-timeline`, `search-posts` |
| REST | `/api/...` | `bluesky-sandbox-api` | 5 REST resources mirroring the MCP tools |
| SKILL | `/skill` | `bluesky-sandbox-skills` | One skill group: `read-bluesky` |

Backed by:
- **Bluesky Social API** at `mocks.naftiko.net/rest/bluesky-social-api/1.0.0` — hosted in [`naftiko/sandboxes`](https://github.com/naftiko/sandboxes/blob/main/specs/bluesky-openapi.yml)

The MCP server requires a bearer token. The deploy ships a dummy `sk-mcp-YYYYYYYYYYYY` so you can wire it into a client immediately. Real deployments swap before redeploying.

## Starter scope vs. full surface

The upstream Bluesky OpenAPI defines **168 operations**. This capability YAML bootstraps **5 representative read-only operations** (profile lookup, actor/post search, two feed reads) so the deploy stays small and the demo is comprehensible. To expose more operations, edit `capability/shared/bluesky-social-api-consumes.yml` and `capability/bluesky-sandbox.naftiko.yml` — add a resource per OpenAPI path and a tool per operation. The Naftiko Framework engine handles the per-operation MCP/REST/SKILL exposure once they are declared.

## Files

| Path | What it is |
|---|---|
| `capability/bluesky-sandbox.naftiko.yml` | The Naftiko Framework capability YAML |
| `capability/shared/bluesky-social-api-consumes.yml` | Imported `consumes` block — points at the central Microcks mock |
| `capability/shared/secrets.yaml` | Dummy MCP server bearer token |
| `Dockerfile` | Builds on `ghcr.io/naftiko/framework:latest`, copies `capability/` into `/app/` — read by every platform |
| `wrangler.toml` | Cloudflare-only — Durable Object–backed `BlueskySandboxContainer` |
| `src/index.ts` | Cloudflare-only — Worker proxy fronting the three engine ports |
| `render.yaml` | Render-only — Blueprint that pins `PORT=3001` to the Dockerfile |

Cloud Run, Railway, and Replit auto-detect the Dockerfile and need no extra config in the repo.

## Per-platform behavior

| Button | Public surface | Notes |
|---|---|---|
| **Cloudflare** | `/mcp` + `/api/...` + `/skill` + landing page on `/` | Worker (`src/index.ts`) proxies three ports through one hostname. |
| **Render** | MCP only on `PORT=3001` | Free tier with cold-starts; pin to `starter` plan in `render.yaml`. |
| **Google Cloud Run** | MCP only on `PORT=3001` | Scales to zero. May require setting `--port=3001` if the Cloud Run UI defaults to 8080. |
| **Railway** | MCP only on the assigned hostname | Auto-detects Dockerfile; no per-repo config. Requires Railway login + billing link. |
| **Replit** | MCP only inside the Replit container | Best for "kick the tires" exploration. |

## Local development

```sh
npm install
npm run dev
```

## Deploy from the CLI instead

```sh
npm install
npm run deploy
```

## Source

- OpenAPI source: <https://github.com/naftiko/sandboxes/blob/main/specs/bluesky-openapi.yml>
- Naftiko Framework: <https://github.com/naftiko/framework>
- Mock host: <https://mocks.naftiko.net>
