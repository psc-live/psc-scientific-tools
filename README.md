# PSC Scientific Tools Directory — V1

A static, data-driven directory for scientific software, online tools, databases and research platforms.

## Files
- `index.html` — directory interface
- `styles.css` — responsive navy/cyan visual system
- `app.js` — search, filters, category cards and detail dialog
- `tools.json` — initial 40-entry catalogue

## Deploy with GitHub Pages
1. In repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
2. Expected URL: https://psc-live.github.io/psc-scientific-tools/

## Important editorial status
The initial entries are a discovery catalogue, not fully audited endorsements. Before promoting each listing as verified, check the provider's current official URL, exact licence, pricing, OS compatibility, version/release status, and usage restrictions. The provisional status and verification note are shown in each detail panel.

## Updating the catalogue
Edit `tools.json`. Keep each record's fields: `id`, `category`, `name`, `description`, `url`, `access`, `level`, `platform`, `status`, `verification`.
