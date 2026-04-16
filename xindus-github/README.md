# Xindus — Landing Page

> Tech-powered air freight, courier & ocean logistics from New Delhi, India.

Live site: [xindus.net](https://www.xindus.net)

---

## Pages

| File | Description |
|------|-------------|
| `index.html` | Main landing page — hero, services, ocean freight, webinar, blog teaser |
| `calculators.html` | All freight calculators — USA Express, USA Lite, Australia, Volumetric, Duty |
| `blogs.html` | Blog listing with category filter and newsletter signup |
| `track.html` | Shipment tracking page |
| `404.html` | Custom 404 error page |

## Assets

| File | Used for |
|------|---------|
| `logo_dark.svg` | Navbar & light backgrounds |
| `logo_with_bg.svg` | Footer (dark background) |
| `logo.svg` | Original logo file |

---

## Deploy on GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Source: **Deploy from branch** → `main` → `/ (root)`
4. Click **Save** — your site is live at `https://yourusername.github.io/repo-name/`

To use a custom domain (e.g. `xindus.net`):
- Add a `CNAME` file containing `xindus.net`
- Point your domain DNS: `A` record → `185.199.108.153` (GitHub Pages IP)

---

## Calculators

- **USA Express** — 7–10 days, Delhi → USA direct, rate card from PDF
- **USA Lite** — 10–15 days, economy rates, per-kg for >10 kg
- **Australia Xpress** — 10–12 days, Delhi → Australia direct
- **Volumetric Weight** — divisor 5000, dimension validation, box surcharge >22 kg
- **Duty & Landed Cost** — live USD/INR rate (auto-fetched), 10% US tariff locked, HSN search

## Notes for developers

- Zero dependencies — pure HTML, CSS, vanilla JS
- Google Fonts loaded via CDN (Cormorant Garamond + Jost)
- USD/INR rate fetched from `api.frankfurter.app` on page load
- Webinar form: wire up `submitWebinar()` to your CRM/webhook in `index.html`
- Update `sitemap.xml` with your actual domain before going live

---

© 2025 Xindus Technologies Pvt. Ltd.
