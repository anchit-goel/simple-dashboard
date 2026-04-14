Fortify Health — Programme Dashboard
===================================

Overview
--------
A lightweight, single-file static dashboard demo for Fortify Health. Shows KPI cards, a compliance trend chart, a state leaderboard, and a mill-level compliance table with search and filters. Data is fictional and embedded directly in `index.html` for demo purposes.

Files
-----
- `index.html` — full dashboard (single-file app). All CSS and JS are embedded; fonts and libs are loaded via CDN.

Run locally
-----------
From the project folder run a simple static server and open the page in your browser:

```bash
cd "/Users/anchitgoel/Desktop/Fortify Healthcare"
python3 -m http.server 8000
open "http://localhost:8000/index.html"
```

Deploy to Vercel
----------------
This is a static HTML file — deploy by placing `index.html` at the repo root and connecting the repo to Vercel. No build step required.

Features
--------
- Single `index.html` file (no frameworks, no npm)
- Responsive layout with collapsible sidebar
- Sidebar navigation with SPA-style hash routing
- KPI cards, Chart.js line chart (monthly compliance by state)
- State leaderboard with sortable columns
- Mill-level table with search, state/status filters, premix-stock progress bars
- Accessible keyboard interactions for navigation and sorting

CDN Dependencies
----------------
- Inter font: https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap
- Chart.js: https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js
- Font Awesome 6: https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css

Editing data
------------
All demo data is defined in the `index.html` JavaScript arrays near the top (`months`, `datasets`, `leaderData`, `mills`). Edit those arrays to change displayed values.

Notes
-----
- All data is fictional and for demonstration only.
- Keep `index.html` at project root for easy Vercel deployment.

License & Credits
-----------------
Built for Fortify Health. UI design and implementation by the project team.
