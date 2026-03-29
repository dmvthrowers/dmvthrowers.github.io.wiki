# Site Architecture

Technical documentation for the DMV Throwers website.

---

## Hosting

- **Platform:** GitHub Pages
- **Domain:** [dmvthrowers.club](https://dmvthrowers.club) (custom domain via `CNAME` file)
- **Build:** None — pure static HTML/CSS/JS, no build step or static site generator
- **Deployment:** Automatic on push to `main` branch

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | Static HTML5 |
| Styling | Inline `<style>` blocks (club pages) / External CSS (VSYC-26 pages) |
| Fonts | Google Fonts — Playfair Display, Montserrat |
| Icons | None (text-based) |
| Forms | Formspree (contact page), JotForm (VSYC sponsor form) |
| Domain | Custom domain via GitHub Pages CNAME |
| SEO | sitemap.xml, robots.txt, JSON-LD structured data, OpenGraph meta |

---

## CSS Architecture

### Club Pages (index, about, events, etc.)
Each page has its own `<style>` block in the `<head>`. CSS variables are defined per-page using `:root`.

### VSYC-26 Pages
All 8 VSYC pages share a single external stylesheet: **`assets/css/vsyc26.css`**

Key design tokens (CSS custom properties):
```css
--navy: #1a2744;
--navy-deep: #0d1428;
--gold: #C9A84C;
--gold-light: #e8c97a;
--red: #C8102E;
--cream: #f5f0e8;
--border: #2a3a5a;
--text-muted: #8090b8;
--text-body: #c8d0e0;
--white: #ffffff;
```

Responsive breakpoints: `768px` (tablet), `480px` (mobile).

---

## JavaScript

Minimal JS, all inline in `<script>` tags at the bottom of each page:

- **Mobile menu toggle** — all pages with a hamburger nav
- **FAQ accordion** — `vsyc26-faq.html` and `faq.html`
- **Countdown timer** — `vsyc26.html` only (counts down to Sept 19, 2026 10:00 AM EDT)
- **Intersection observer** — removed from VSYC pages after multi-page split (single-section pages don't need it)

---

## SEO & Structured Data

- **JSON-LD Event schema** on `vsyc26.html` (landing page only)
- **OpenGraph meta tags** on all pages (`og:title`, `og:description`, `og:type`, `og:image`)
- **Twitter card meta** on VSYC pages
- **sitemap.xml** lists all public pages
- **robots.txt** allows all crawlers, points to sitemap
- **Favicon** — `assets/images/logo.png` linked on all pages

---

## Third-Party Embeds

| Service | Page | Purpose |
|---------|------|---------|
| JotForm | `vsyc26-sponsors.html` | Sponsor interest form |
| Formspree | `contact.html` | Contact form (needs account setup) |
| Google Fonts | All pages | Playfair Display + Montserrat |
| Google Maps | `vsyc26-venue.html` | Directions link (not embedded) |

---

## Known Considerations

- **OneDrive sync** can interfere with `mkdir` / directory creation when developing locally on Windows — use `Write` or file creation tools that handle this automatically
- **GitHub Pages caching** may delay updates by a few minutes after push
- **No build pipeline** — changes go live immediately on push to `main`
- **Nav/footer duplication** — VSYC-26 pages duplicate the nav and footer in each file (no templating system). Changes to nav structure require updating all 8 VSYC files
