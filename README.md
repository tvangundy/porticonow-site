# porticonow-site

Why-we-do-this site for [porticonow.com](https://porticonow.com) — a conviction case for private Porticos you host (cloud, edge, or home), shared only with people you invite. Top-of-funnel with CTAs into beta and product; onboarding lives at [web.porticoworks.dev](https://web.porticoworks.dev).

## Update the site

- Page copy: `index.html`
- Layout and typography: `styles.css`
- Brand mark: `logo.png`; tab icons: `favicon.ico`, `favicon.svg`, `favicon-*.png`, `apple-touch-icon.png`, `apple-touch-icon-152.png`, `icon-192.png`, `icon-512.png`; PWA manifest: `manifest.webmanifest` (Add to Home Screen on iOS/Android). Browsers also fetch `/favicon.ico` directly — keep it at repo root.
- Invite deep links (Portico Mobile Camera → app): `.well-known/apple-app-site-association` and `.well-known/assetlinks.json` — keep in sync with **ws-website** / **porticoworks-site**.

No build tools. Preview with `task preview` (http://localhost:4322). Override the port with `task preview PORT=8080`.

Analytics uses the shared Portico Tag Manager container, loaded only after a visitor allows analytics cookies. Global Privacy Control and Essential only keep analytics off. Tracked URLs omit query strings, fragments, and email addresses. Local preview stays quiet unless the URL includes `?analytics_debug=1`.

## Publish on GitHub Pages

1. Repository: `tvangundy/porticonow-site` (public), branch `main`.
2. **Settings → Pages** → Deploy from a branch → `main` / `/(root)`.
3. **Custom domain:** `porticonow.com` (keep the `CNAME` file in the repo).
4. After DNS is healthy, enable **Enforce HTTPS**.

## GoDaddy DNS for porticonow.com

In GoDaddy: **My Products → Domains → porticonow.com → DNS**. Remove domain-forwarding and conflicting `@` / `www` records, then add:

| Type | Name | Value | TTL |
| --- | --- | --- | --- |
| A | @ | 185.199.108.153 | 1 hour |
| A | @ | 185.199.109.153 | 1 hour |
| A | @ | 185.199.110.153 | 1 hour |
| A | @ | 185.199.111.153 | 1 hour |
| CNAME | www | tvangundy.github.io | 1 hour |

Do not add a wildcard (`*`) record. Propagation can take up to 24 hours.

## Related sites

| URL | Repo | Role |
| --- | --- | --- |
| porticonow.com | this repo | Why we do this / control + placement |
| web.porticoworks.dev | ws-website | Product + onboarding |
| porticoworks.dev | porticoworks-site | Company + legal |
