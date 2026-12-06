# Cloudflare Workers deployment

This directory is the static asset root for the `railway-profitnessgym` Worker. The Worker serves the site and forwards `/api/*` requests to the Railway API, keeping browser authentication cookies same-origin.

## Deploy

1. In Cloudflare, enable the `preco0011.workers.dev` subdomain for the account.
2. From this directory, deploy with Wrangler:

   ```powershell
   npx wrangler login
   npx wrangler deploy
   ```

3. In **Workers & Pages > railway-profitnessgym > Settings > Variables and Secrets**, add the production variable `BACKEND_API_URL` with the value `https://railway-profitnessgym-production.up.railway.app`. Do not add `/api` or a trailing path. Redeploy after changing variables if prompted.
4. Confirm the Worker URL is `https://railway-profitnessgym.preco0011.workers.dev`.

No frontend build command is needed. The Wrangler configuration deploys the static files as Worker assets and runs the Worker first for `/api` requests. Keep backend credentials only in Railway, never in Cloudflare or frontend files.

For local development, create a local `.dev.vars` file containing `BACKEND_API_URL=https://railway-profitnessgym-production.up.railway.app`; it is ignored by Git. Configure Railway environment variables as described in `../backend/RAILWAY.md`.
