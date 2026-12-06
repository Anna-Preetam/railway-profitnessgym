# Cloudflare Workers deployment

This directory is the static asset root for the `railway-profitnessgym` Worker. The Worker serves the site and forwards `/api/*` requests to the Railway API, keeping browser authentication cookies same-origin.

## Deploy

1. In Cloudflare, enable the `preco0011.workers.dev` subdomain for the account.
2. Deploy this project with Wrangler from the `frontend/` directory:

   ```powershell
   npm ci
   npx wrangler login
   npm run deploy
   ```

3. Confirm the Worker URL is `https://railway-profitnessgym.preco0011.workers.dev`.

No frontend asset build command is needed. The frontend package provides the Wrangler CLI; `npm run deploy` deploys the static files as Worker assets, routes `/api` requests through `worker.js`, and sets `BACKEND_API_URL` to the Railway API. This URL is public configuration, not a secret. Keep backend credentials only in Railway, never in Cloudflare or frontend files.

For Cloudflare Git builds, set the project root to `frontend`, install command to `npm ci`, and deploy command to `npm run deploy`; use this repository's `wrangler.toml`, not a dashboard-created Hello World script. If the deployed root or `/gym.html` still displays “Hello world”, Cloudflare is serving a different Worker/version—verify the Worker name and deployment source, then deploy again from this directory. Configure Railway environment variables as described in `../backend/RAILWAY.md`.
