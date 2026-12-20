# OB APP Tracker: Deployinn deployment guide

This guide covers deploying the existing Angular application to Deployinn and connecting it to the
existing Supabase project. It does not create a new database. Supabase stays the only data store.

## 1. What runs where

| Part | Where | Notes |
| --- | --- | --- |
| Angular web app | Deployinn | Prebuilt in `dist/ob-app-tracker/browser`, served by `server.mjs` |
| Data, Auth, RLS | Supabase project `zmtaizhzorokgkwerrhs` | Already exists. Migrations are in `supabase/migrations/`. |
| Configuration | Deployinn environment variables | `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY`. No secrets in files. |

`server.mjs` is a dependency-free Node server (Node 18 or newer). It does three things:

1. **Serves the Angular build**, with long-term caching for hashed assets and no caching for `index.html`.
2. **Handles SPA routing.** Any path that is not a real file returns `index.html`, so refreshing
   `/jobs`, `/tracker` or `/reset-password` works. Missing asset files return a real 404.
3. **Injects Supabase configuration at runtime** from environment variables. Changing a value in
   Deployinn takes effect after the next deploy, with no rebuild.

The server reads `PORT`, which the platform sets.

## 2. Files in this ZIP

Included: source, `dist/` (prebuilt production bundle), `server.mjs`, `package.json`,
`package-lock.json`, `supabase/migrations/` (all SQL migrations), `supabase/tests/`, `scripts/`, `README.md`,
`DEPLOYMENT_README.md`.

Excluded on purpose: `node_modules/`, `.git/`, `.env` (and any `.env.*` other than `.env.example`),
`.angular/`, private keys and credential files. The `.deployinnignore` file blocks these from upload.
The ZIP contains no Supabase keys: the bundle holds only the placeholder, and the real values come from
Deployinn's settings.

## 3. Before you deploy

1. **Review the migrations** in `supabase/migrations/` and apply them to Supabase if you have not
   already done so. The order is `0001_schema.sql`, `0002_security.sql`, `0003_seed_demo_jobs.sql`.
   Apply them to staging first. The migrations run in Supabase; the Deployinn deploy does not apply them.
2. **Confirm the key type.** Use the **publishable** key. Never use `service_role` or `sb_secret_` keys in
   this app. The server refuses to start with a privileged key.
3. **Install the Deployinn CLI** (needs Node 18 or newer):

   ```bash
   npm install -g deployinn
   deployinn login
   ```

   `npx deployinn login` and `npx deployinn deploy` also work without a global install.

## 4. Deploy

Run these commands from the project folder (the unzipped `ob-app-tracker/`):

```bash
# 1. First deploy. Creates the project and writes .deployinn.json with its id.
deployinn deploy

# 2. Add the Supabase settings. Replace the placeholder with your real publishable key.
deployinn env set <project-name> SUPABASE_URL=https://zmtaizhzorokgkwerrhs.supabase.co
deployinn env set <project-name> SUPABASE_PUBLISHABLE_KEY=<your-publishable-key>

# 3. Redeploy so the running app picks up the variables.
deployinn deploy
```

Use the project name that `deployinn deploy` prints. Alternatively, add the variables in the Deployinn
dashboard. You can also use `deployinn deploy --env SUPABASE_URL=… --env SUPABASE_PUBLISHABLE_KEY=…`,
but the shell history then contains the key, so the `env set` route is safer.

The CLI prints the live address when the deploy finishes.

> **Caveat.** Deployinn's public documentation does not describe static Angular apps, and it does not say
> how it runs `package.json` scripts. This guide assumes it starts the app with `npm start`, which runs
> `node server.mjs`, and that it sets `PORT`. Confirm this on the first deploy (see section 6). If the
> platform serves the folder directly instead, you will need to check its SPA rewrite settings.

## 5. Environment variables in Deployinn

| Variable | Required | Value | Notes |
| --- | --- | --- | --- |
| `SUPABASE_URL` | Yes | `https://zmtaizhzorokgkwerrhs.supabase.co` | Project URL. Must match `https://<ref>.supabase.co`. |
| `SUPABASE_PUBLISHABLE_KEY` | Yes | The project's publishable key | Public by design. Never use a `service_role` or `sb_secret_` key. |
| `PORT` | Set by platform | Platform value | Do not set manually. |
| `STATIC_DIR` | No | Default `dist/ob-app-tracker/browser` | Only if you move the build output. |

If either Supabase value is missing or invalid, the app loads and shows the "Setup required" page.
It does not fall back to local storage.

## 6. Verify the deployment

Replace `<address>` with the live address from the CLI.

```bash
curl -s https://<address>/healthz          # expect: ok
curl -s https://<address>/jobs | grep -o 'window.__APP_CONFIG__=[^;]*'   # shows the Supabase URL
```

Then, in a browser:

1. Open `https://<address>/jobs` directly and refresh. You should land on the sign-in page with no error.
2. Open `https://<address>/reset-password`. The page should load, with a notice to use the email link.
3. Sign in with a test account. The dashboard should load your data.
4. Open DevTools and check the console for errors.

If the sign-in page shows "Setup required", the variables are missing or the app was not redeployed
after you added them.

## 7. Connect Supabase to the live address

This step is required. Without it, sign-in redirects and password-reset emails will fail.

In the Supabase dashboard, open **Authentication → URL Configuration**:

- **Site URL:** `https://<address>` (or your custom domain)
- **Redirect URLs:** add `https://<address>/login` and `https://<address>/reset-password`

Keep the local URLs (`http://localhost:4200/...`) if you still develop locally.

If you add a custom domain in Deployinn, repeat this step with the new domain.

## 8. Security checklist

- [ ] Only the publishable key is set in Deployinn. No `service_role`, `sb_secret_`, database password or access token.
- [ ] The migrations were applied to Supabase and the RLS policies are enabled.
- [ ] `verify:rls` was run against staging with two test accounts (`npm run verify:rls`), and it passed.
- [ ] Supabase Auth redirect URLs include the Deployinn address.
- [ ] `.env` was not uploaded. Check the ZIP or the Deployinn file list.
- [ ] Email confirmation settings match what you want for production.

The server adds basic security headers (`X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options`,
`Permissions-Policy`). It does not set a Content-Security-Policy yet. Adding one needs testing against
Supabase and Angular's inline styles first.

## 9. Updating the app

1. Make changes locally. Run `npm test` and `npm run build`.
2. Run `deployinn deploy` from the project folder. `.deployinn.json` tells the CLI which project to update.

Changing only environment variables needs `deployinn deploy` as well, because the app reads them on
startup.

## 10. Local production check

Test the production server on your own machine before deploying:

```bash
npm install
npm run build
SUPABASE_URL=https://zmtaizhzorokgkwerrhs.supabase.co \
SUPABASE_PUBLISHABLE_KEY=<your-publishable-key> \
PORT=8080 npm start
```

Open `http://localhost:8080/jobs` and refresh. You should see the sign-in page.

## 11. Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| "Setup required" page | Variables missing or not redeployed | Run `deployinn env set` for both variables, then `deployinn deploy` |
| Server exits at start: "privileged key" | A `service_role` or `sb_secret_` key was used | Replace it with the publishable key |
| Refresh on a deep link gives 404 | The platform is serving the folder directly, not `server.mjs` | Confirm the start command; check the platform's SPA rewrite settings |
| Sign-in fails with a redirect error | Supabase redirect URLs do not include the live address | Complete section 7 |
| "No build found" at start | `dist/` is missing from the ZIP or the upload | Run `npm run build`, then deploy again |
| Data does not load after sign-in | Migrations not applied, or RLS policy error | Check the migrations in Supabase and the browser console |
