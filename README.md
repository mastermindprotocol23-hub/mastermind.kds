# Kitchen Display — GitHub Pages

The supplied page is saved as `index.html` so GitHub Pages can serve it as the site's entry page.

## Deploy

1. Upload the contents of this folder to the root of your GitHub repository (or to the folder you selected for GitHub Pages).
2. Keep the existing `config.js` and `turso.js` files in the **same directory** as `index.html`.
3. In GitHub, open **Settings → Pages** and select the branch and folder containing `index.html` (for example, `main` / `/(root)`).
4. Save and open the published Pages URL.

## Important

The original HTML references `config.js` and `turso.js`. They were not included with the supplied file, so this package does not invent or replace them. The page layout is preserved, but POS/Turso syncing and connected data require the project's original versions of those files and their existing configuration.
