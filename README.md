# Something Smells at Airgas

First-draft campaign site for Teamsters Local 14, built as a single static page for GitHub Pages and the domain **somethingsmellsatairgas.com**.

This page is meant for geofenced ads aimed at Airgas corporate offices and facilities. The closing section includes the workers' signed petition to upper management. There is no public call to action. This is v2 (v1 is kept in `../somethingsmellsatairgas-site-v1/`). Counsel should review the copy before the site goes live.

## Local preview

Serve the folder (any static server) and open `index.html`:

```bash
python3 -m http.server 8080 --directory /workspace/somethingsmellsatairgas-site
```

Then visit `http://localhost:8080`.

## GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repo settings, enable GitHub Pages from the `main` branch (root).
3. The included `CNAME` file already points to `somethingsmellsatairgas.com`.
4. When you are ready to go live, in GoDaddy set the domain’s DNS to GitHub Pages (A records for `@` and a `www` CNAME, or the records GitHub shows at the time of setup). Do not change DNS until you are ready to deploy.

## Contents

- `index.html` — the campaign page
- `styles.css` — mobile-first styles
- `CNAME` — custom domain for GitHub Pages
- `assets/cartoon.png` — hero illustration
- `assets/granados-cutout.png` — operations manager photo (background removed) used with the speech bubbles
