# Mahmoud Taha — Portfolio

A single-file, static portfolio site. No build step, no dependencies — just `index.html`.

## Preview locally

Open `index.html` directly in a browser, or serve it:

```bash
npx http-server -p 8080
```

## Editing

Everything lives in `index.html` — content, styles, and scripts are all inline.
Content sections (in order): Hero, Services, About, Portfolio, Contact.

The CV download button embeds `Mahmoud-Taha-CV.pdf` as base64 directly in the page
(search for `CV_PDF_BASE64`). To update the CV, re-generate that base64 string and
replace it.

## Deploying to GitHub Pages

1. Create a new **public** repository on GitHub under `mahassan-v` (e.g. `mahmoud-taha-portfolio`).
2. From this folder:
   ```bash
   git remote add origin https://github.com/mahassan-v/mahmoud-taha-portfolio.git
   git branch -M main
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Source → Deploy from a branch → `main` / `/(root)`**.
4. Your site goes live at `https://mahassan-v.github.io/mahmoud-taha-portfolio/`.

To use a custom domain, add a `CNAME` file with the domain name and configure your
DNS provider per GitHub's custom domain docs.
