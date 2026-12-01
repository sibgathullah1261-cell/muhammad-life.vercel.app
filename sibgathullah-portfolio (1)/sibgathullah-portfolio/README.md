# Muhammad Sibgathullah — Personal Biography & Portfolio

Premium, fully responsive personal website combining biography, academic portfolio, CV, and personal brand.

## Quick start

1. Open `index.html` in a modern browser (or serve the folder with any static server).
2. Replace `assets/profile-placeholder.jpg` with your real photograph.
3. Add gallery images under `assets/` and update paths via the Admin Dashboard.
4. Update email and social links in Admin or in `js/data.js`.

## Design

- **Palette:** White / deep navy / subtle gold
- **Typography:** Playfair Display (headings) + Inter (body)
- **Features:** Dark/light mode, smooth scroll, animated stats, interactive timeline, filterable gallery, contact form, SEO-friendly structure

## Admin Dashboard

- Open `admin/index.html`
- Default password: **admin123** (change immediately under Password panel)
- Edit biography, achievements, research, education, skills, gallery, social links
- Click **Save all changes** — content is stored in the browser’s localStorage and loads on the main site
- **Export JSON** to download a backup you can keep or commit
- Contact form messages appear under **Messages** (same browser only)

### Production note

localStorage is ideal for personal use and demos. For a live server:

- Replace localStorage with a small backend (Node, PHP, or a headless CMS), or
- Export JSON from Admin and replace the contents of `js/data.js` with the exported data, then redeploy.

## Content accuracy

Only information you provided is used. Research papers, specific awards, and certificates are placeholders until you add real titles, dates, and PDFs via Admin.

## File structure

```
sibgathullah-portfolio/
├── index.html          # Main site
├── css/styles.css
├── js/
│   ├── data.js         # Default content (source of truth if no localStorage)
│   └── main.js
├── admin/
│   ├── index.html
│   └── admin.js
├── assets/             # Place photos here
└── README.md
```

## Customisation tips

- **Photo:** Put your image in `assets/` (e.g. `assets/profile.jpg`) and set the path in Admin → Personal.
- **Gallery:** Same process; categories match the filter buttons.
- **Research PDFs:** Host files in `assets/` or link to an external URL in the PDF field.
- **Contact form:** Currently saves to localStorage. Connect Formspree, Netlify Forms, or your own API for real email delivery.

Built to feel calm, academic, and premium — suitable for academics, researchers, conference organisers, and future business leaders.
