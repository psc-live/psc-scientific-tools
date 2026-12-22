# PSC Scientific Tools Directory — V1

A static, data-driven directory for scientific software, online tools, databases and research platforms.

## Files
- `index.html` — directory interface and metadata
- `styles.css` — responsive navy/cyan visual system
- `app.js` — search, filters, category cards and detail dialog
- `tools.json` — 80-entry catalogue (PSC-001 to PSC-080)

## Deploy with GitHub Pages
1. In repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
2. Expected URL: https://psc-live.github.io/psc-scientific-tools/

## Important editorial status
The catalogue is a discovery resource, not an endorsement. All 80 entries currently carry the status “Pre-publication review required”. Before changing an entry to verified, check the provider's official destination, current release, exact licence, pricing, operating-system compatibility, and usage restrictions. Keep the verification note specific to the tool and document the date and source of the check.

## Updating the catalogue
Edit `tools.json`. Preserve unique sequential PSC IDs and valid category names. Keep each record's fields: `id`, `category`, `name`, `description`, `url`, `access`, `level`, `platform`, `status`, `verification`.
