# Chung Jun Vun — portfolio

A four-page, static portfolio built around the supplied Luique personal portfolio template, customized with a dark theme and Jun Vun's existing portfolio content.

## Publish on GitHub Pages

1. In repository **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/docs`.
2. Set `site_url` in `site.json` to the published URL without a trailing slash.
3. Run `python3 build.py`, then commit the updated files in `docs/`.

The published pages require no server-side code or build step. Theme scripts and icon fonts are included locally; Jost, Roboto and Caveat are requested from Google Fonts when available.

## Edit the site

- Shared page shell and navigation: `src/header.html`, `src/footer.html`
- Page content: `src/index.html`, `src/about.html`, `src/projects.html`, `src/contact.html`
- Page metadata and canonical URL: `site.json`
- Theme styling: `docs/assets/css/style.css`, `docs/assets/css/dark.css`, `docs/assets/css/portfolio-theme.css`
- Template behavior: `docs/assets/js/common.js`
- Portfolio images: `docs/assets/images/`
- Current résumé: `docs/assets/files/Chung_Jun_Vun_Resume_2026.pdf`

Run `python3 build.py` after editing a page template or `site.json`. To preview locally, open `docs/index.html` or serve the `docs/` directory with a static file server.

Project screenshots and descriptions are in `docs/assets/images/projects/` and `src/index.html` / `src/projects.html`. Contact links open an email app; the site does not use a form backend.
