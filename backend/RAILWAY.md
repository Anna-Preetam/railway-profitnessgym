# Railway backend deployment

Deploy this API as a Node.js service from the repository:

1. Set the Railway service **Root Directory** to `/backend`.
2. Railway detects the Node project and installs dependencies from `package-lock.json`. Use `npm ci` as the build command if Railway does not detect it.
3. Set the start command to `npm start`.
4. Add the variables listed in the repository-root `.env.example` to the Railway service. The database, session secrets, public frontend origin, and Supabase settings are required. The Google, WhatsApp, Resend, and SMTP settings are required only for the corresponding sign-in or email features. Railway supplies `PORT`; do not set it manually.
5. Generate a Railway public domain and confirm it is `https://railway-profitnessgym-production.up.railway.app`.
6. In MongoDB Atlas, allow connections from the deployed service and ensure the `MONGO_URI` database user has only the required permissions.

Set `APP_BASE_URL` and `FRONTEND_ORIGIN` to `https://railway-profitnessgym.preco0011.workers.dev`. `AUTH_SESSION_SECRET` and `PHONE_OTP_SECRET` must be long, random, stable values; do not let the app generate a new session secret on each restart. The frontend origin enables credentialed CORS and secure cookies when the API is accessed directly; the Cloudflare Worker proxy also keeps browser API calls same-origin.

Configure Google OAuth's authorized JavaScript origin to the Cloudflare URL. Email OTP uses Supabase; email contact uses Resend; password setup/reset uses SMTP; and phone OTP uses an approved WhatsApp Cloud API authentication template. Keep all corresponding credentials in Railway variables. User/admin/staff authorization continues to rely on the MongoDB allowlists described by the application.
