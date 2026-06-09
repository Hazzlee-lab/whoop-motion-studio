# WHOOP Motion Studio Site

This folder is ready to publish as a static site.

## Files
- `index.html` redirects to `privacy-policy.html`
- `privacy-policy.html` is the actual policy page you can link in the WHOOP dashboard

## Publishing options
### GitHub Pages
1. Create a new GitHub repo.
2. Upload the contents of this `site/` folder.
3. Enable Pages on the `main` branch and `/ (root)`.
4. Wait for the `github.io` URL.

### Cloudflare Pages
1. Create a new Pages project.
2. Connect the repo or upload the `site/` folder.
3. Deploy.
4. Use the generated `pages.dev` URL in WHOOP.

## WHOOP redirect URI
Use:
`http://127.0.0.1:8765/callback`

