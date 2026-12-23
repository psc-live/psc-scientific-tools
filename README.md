# PSC Scientific Tools Directory — V1

A static, data-driven directory for scientific software, online tools, databases and research platforms.

## Files
- `index.html` — directory interface and metadata
- `styles.css` — responsive navy/cyan visual system
- `app.js` — search, filters, category cards and detail dialog
- `tools.json` — 101-entry catalogue (PSC-001 to PSC-101)

## Deploy with GitHub Pages
1. In repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
2. Expected URL: https://psc-live.github.io/psc-scientific-tools/

## Important editorial status
The catalogue is a discovery resource, not an endorsement. As of 22 December 2026, 87 legacy entries were checked against official project/provider sources; five additional entries (PSC-097 to PSC-101) were reviewed on 23 December 2026. XCrySDen and WRF have now been reviewed; their entries record release, licensing, platform and installation caveats where relevant. A source review does not constitute a legal opinion or an endorsement. Before using or redistributing software, consult the provider's current release notes, exact licence, pricing, operating-system compatibility, and usage restrictions. Each reviewed entry records the source and review date where available.

## Categories

The directory currently contains eleven categories and 101 tools, including Medical & Health Physics and Agricultural Science & Precision Farming. The agricultural category covers crop simulation, soil and water systems, remote sensing, drone mapping and agroclimatology data.

## Updating the catalogue
Edit `tools.json`. Preserve unique sequential PSC IDs and valid category names. Keep each record's fields: `id`, `category`, `name`, `description`, `url`, `access`, `level`, `platform`, `status`, `verification`, and `levels` (an array containing one or more of Beginner, Intermediate, Advanced).
