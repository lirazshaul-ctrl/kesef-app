# הכסף שלי בכרטיס

Personal credit-card expense tracker (Hebrew, RTL). Installable web app (PWA), hosted on GitHub Pages.

- **Data:** Supabase (project `kesef-app`), table `public.expenses`, protected by row-level security — each user reads and writes only their own rows. This repository holds code only, no financial data.
- **Files:** `index.html` (the whole app), `manifest.json` + icons (home-screen install), `sw.js` (offline shell).
- **Backups:** monthly Excel export runs in the private repository `kesef-backups`.

The Supabase URL and publishable key in `index.html` are public by design; access is enforced by row-level security.
