# Waimai deployment readiness

## Current storefront

The Nuxt storefront is in `apps/web-app`. It is a pnpm workspace package named `@nextorders/web-app`.

Build from the repository root:

```bash
corepack enable
corepack prepare pnpm@10.32.1 --activate
pnpm install --frozen-lockfile
pnpm --filter @nextorders/web-app build
```

## Required service configuration

The storefront is an API client; it does not currently contain its own production restaurant/order API. Configure these runtime variables before opening the public site:

| Variable | Purpose |
| --- | --- |
| `NUXT_API_URL` | Base URL of the food marketplace API |
| `NUXT_API_TOKEN` | Server-side API authorization token |
| `NUXT_PUBLIC_CHANNEL_ID` | Storefront/channel identifier |

Do not commit API tokens or other secrets to Git. The included Essence service is a demonstration backend and uses non-durable in-memory order storage. It must not be used as the production order database.

## Cloudflare launch requirements

1. Connect the `VizThoughts/waimai` repository to a Cloudflare Workers project.
2. Select the Nuxt application under `apps/web-app` and configure the monorepo install/build commands above.
3. Configure the three API variables in the Worker environment. Keep `NUXT_API_TOKEN` as a secret.
4. Deploy the API separately, backed by durable storage (planned: Cloudflare D1). Set `NUXT_API_URL` to that deployed API.
5. Run an end-to-end test for restaurant discovery, menu loading, cart, checkout and order persistence before announcing the site as accepting orders.

Cloudflare's current Nuxt deployment guidance uses Workers (rather than starting a new Nuxt deployment on Pages): https://developers.cloudflare.com/workers/framework-guides/web-apps/more-web-frameworks/nuxt/

## Launch status

The Waimai visual storefront branding is committed. A public URL is not yet available: Cloudflare account authorization and a production API endpoint/token have not been supplied or configured. Until those are in place, deployment would either be blocked or produce a storefront without live restaurant data.
