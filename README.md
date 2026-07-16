# Doctoral Program in ICT — University of L'Aquila (static mirror)

Static replica of https://phdict.disim.univaq.it/ (WordPress), generated on 2026-07-16
for migration to GitHub Pages.

## How this copy was made

- Full `wget --mirror` of the live site (2026-07-16), with links converted to relative paths
  so the site works both at `https://<user>.github.io/<repo>/` and at the custom domain.
- A few pages returned **HTTP 500 on the live server** (`/alumni/`, `/xxviii-ciclo/` … `/xxxvi-cycle/`,
  and the older `/xxix-ciclo/`, `/xxx-ciclo/`, `/xxxi-ciclo/`, `/courses-and-seminars/`,
  `/doctoral-program/regulation-of-training-activities/`). These were recovered from the
  Wayback Machine snapshot of 2026-05-19 and grafted in at their current URLs.
- Dynamic WordPress endpoints (search, RSS feeds, `wp-json` REST API, comments, xmlrpc)
  are not part of a static site and were removed. The search box in the theme will not work.
- A handful of theme asset files (some Bizberg demo images/fonts) were already 404 on the
  live server; they are missing here too, with no visual impact.

## Publishing on GitHub Pages

1. Create a new repository (e.g. `phdict`) on GitHub.
2. Push this folder's contents to the `main` branch.
3. Repository → Settings → Pages → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. The site will be served at `https://<user>.github.io/phdict/`.

The `.nojekyll` file tells GitHub Pages to serve files as-is (no Jekyll processing) — keep it.

## Switching the DNS later

1. In Settings → Pages → Custom domain, enter `phdict.disim.univaq.it`
   (this creates a `CNAME` file in the repo).
2. Ask the university DNS admins to change the record for `phdict.disim.univaq.it`
   to a `CNAME` pointing at `<user>.github.io.`
3. Once DNS propagates, enable **Enforce HTTPS** in the Pages settings.

Internal links are relative, so no changes to the files are needed when the domain switches.
