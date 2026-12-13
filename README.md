# CS2 Match Tracker — PWA

A mobile-first installable web app. On iPhone, open the deployed HTTPS URL in Safari, tap Share → Add to Home Screen.

## Project contents
- `public/` — installable PWA frontend (manifest, service worker, icons, app UI)
- `server/` — Steam OpenID authentication and protected match API
- `render.yaml` — optional Render deployment blueprint

## Important
This is source code, not a hosted website. I cannot publish it to a public hosting account from this chat. To use it on an iPhone, deploy the server and frontend to HTTPS first. Steam OpenID requires a real public HTTPS callback URL.

Steam login does not itself expose CS2 match history. The backend uses Leetify as the match-data provider; you must supply an API token accepted by Leetify and the account must have tracked matches. Check Leetify's current API documentation and terms before production use:
https://api-public-docs.cs-prod.leetify.com/

## Configure and deploy
1. Create a GitHub repository and upload this folder.
2. Deploy `server/` as a Node web service (Node 20+).
3. Set environment variables from `server/.env.example`.
4. Set `APP_BASE_URL` and `STEAM_RETURN_URL` to your deployed server's HTTPS URL.
5. Set `MOBILE_REDIRECT_URI` to `https://YOUR-PWA-DOMAIN/auth-complete` (web callback).
6. Set `FRONTEND_ORIGIN` to your deployed static-site origin.
7. Deploy `public/` as a static site. Configure its API base URL in `public/config.js`.
8. Open the HTTPS static-site URL in Safari → Share → Add to Home Screen.

For production, use a persistent session store, CSRF/state protection, strict CORS, rate limits, privacy policy, and provider-approved API credentials. The starter uses a short-lived signed app token after Steam OpenID.

## Environment
See `server/.env.example`. Never put API tokens or JWT secrets in frontend files.
