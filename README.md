# inmanu.eu

One-page landing site for **InManu** (*Intelligence in human hands.*) — Warehouse Management Systems (WMS).

## Structure

- `index.html` — self-contained single-page site (HTML, CSS, minimal JS, no build step required)
- `CNAME` — custom domain configuration for GitHub Pages (`inmanu.eu`)
- `assets/logo.png` — transparent, trimmed InManu logo
- `assets/logo-original.jpg` — original logo image (used for Open Graph preview)
- `assets/favicon.svg` — vector favicon

## Deploy to GitHub Pages

1. Push the contents of this folder to your GitHub repository (e.g. `inmanu-site` or `<org>.github.io`).
2. In the repository go to **Settings → Pages**:
   - **Source**: Deploy from a branch (`main` / `/ (root)`).
   - **Custom domain**: `inmanu.eu` (will auto-detect from `CNAME`) and enable **Enforce HTTPS**.
3. Configure DNS records for `inmanu.eu` at your domain registrar:
   - **A records** for apex (`@`):
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - **CNAME record** for `www` pointing to `<your-github-username-or-org>.github.io`.
