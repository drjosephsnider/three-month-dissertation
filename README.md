# The Three-Month Dissertation: book website

A one-page promotional site. Files: `index.html` (content), `style.css` (design), `assets/` (images and video).

## Publish free on GitHub Pages
1. Create a free account at github.com and a new **Public** repository (for example `three-month-dissertation`).
2. **Add file > Upload files**: drag in `index.html`, `style.css`, `README.md`, and the `assets` folder. Click **Commit changes**.
3. **Settings > Pages**: Source = **Deploy from a branch**, Branch = `main`, folder `/ (root)`, **Save**.
4. In a minute or two the site is live at `https://YOURUSERNAME.github.io/three-month-dissertation/`.

## Common edits
- **Add the Amazon link at launch.** In `index.html`, replace
  `<span class="btn btn-primary" aria-disabled="true">Coming soon on Amazon</span>`
  with
  `<a class="btn btn-primary" href="PASTE-AMAZON-URL">Buy on Amazon</a>`
- **Change wording:** open `index.html` on GitHub, click the pencil icon, edit, **Commit changes**.
- **Replace your photo:** upload a new square image named `joseph.webp` (or `.jpg`, then update the file name in `index.html`) to `assets/`.
- **Undo:** open the file's **History** and restore an earlier version.
- **Custom domain (optional):** Settings > Pages > Custom domain, add the DNS record GitHub shows, then tick Enforce HTTPS.

Keep the site promotional (link buyers to Amazon); GitHub Pages is not meant for running a store.
