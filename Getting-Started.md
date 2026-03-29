# Getting Started

This guide helps new contributors understand how to work with the DMV Throwers website repository.

---

## Cloning the Repo

```bash
git clone https://github.com/dmvthrowers/dmvthrowers.github.io
cd dmvthrowers.github.io
```

If you plan to contribute changes, **fork the repo first**, then submit pull requests from your fork.

---

## Repository Structure

```
/ (root)
├── index.html                  # Homepage
├── about.html                  # About the club
├── events.html                 # Upcoming events & meetups
├── gallery.html                # Photo gallery
├── resources.html              # Beginner resources & guides
├── faq.html                    # Club FAQ
├── contact.html                # Contact form
├── vsyc26.html                 # VSYC-26 landing page (hero + about)
├── vsyc26-divisions.html       # VSYC-26 divisions
├── vsyc26-schedule.html        # VSYC-26 schedule
├── vsyc26-register.html        # VSYC-26 registration + music upload
├── vsyc26-sponsors.html        # VSYC-26 sponsor tiers + JotForm
├── vsyc26-venue.html           # VSYC-26 venue info
├── vsyc26-rules.html           # VSYC-26 contest rules
├── vsyc26-faq.html             # VSYC-26 FAQ + contact
├── sitemap.xml                 # Sitemap for search engines
├── robots.txt                  # Crawl directives
├── CNAME                       # GitHub Pages custom domain
└── assets/
    ├── css/
    │   └── vsyc26.css          # Shared stylesheet for VSYC-26 pages
    ├── images/
    │   ├── logo.png            # Club logo (also used as favicon)
    │   ├── events/             # Monthly event flyers
    │   ├── gallery/            # Club photos
    │   └── logos/              # Logo variants
    └── documents/              # PDFs, presentations, sponsor packages
```

---

## Running the Site Locally

This is a **static HTML site** — no build step required.

1. Open any `.html` file directly in your browser, or
2. Use a local server for accurate path resolution:

```bash
# Python 3
python -m http.server 8000

# Node.js (if npx available)
npx serve .
```

Then visit `http://localhost:8000`.

---

## Before You Contribute

1. Read the [[Contributing Guide]]
2. Check [open issues](https://github.com/dmvthrowers/dmvthrowers.github.io/issues)
3. Keep formatting consistent with existing pages
4. Test your changes locally before submitting a PR
