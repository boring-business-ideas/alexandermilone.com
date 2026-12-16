# alexandermilone.com

Alexander Milone's one-page site. GitHub Pages serves the repository root exactly as committed.

## Conventions

- Vite is only the dev server: `vite build` output never ships. Whatever is in the root (`index.html`, `main.css`, `main.js`, `fonts/`, `public/`) is the site, so keep it plain HTML, CSS and browser JavaScript with root-absolute paths (`/main.css`) and no npm imports.
- The Content-Security-Policy in `index.html` is `default-src 'self'`. Self-host anything new (fonts as `.woff2` in `fonts/` with their licence, files in `public/`) and put styles in `main.css` and scripts in `main.js`, not inline. Third-party embeds need a CSP change first.
- New entries in the Writing, Press and Public Testimonies tables go at the top (newest first), copying an existing row: title, `<br><em>Outlet</em>`, `target="_blank" rel="noopener noreferrer"`, and the date as "Month, YYYY".
- Motion in `main.js` checks `reducedMotion`, and hover effects check `canHover`. Do the same for anything new.
- Commit subjects are short imperative sentences: "Give the Public Commentary row a source line and arrow".

## Gotchas

- Before changing the share card, read the comment at the top of `_og/og-image.html`: it says how to render the PNG, and a changed card needs a new filename and an updated `og:image` tag.
