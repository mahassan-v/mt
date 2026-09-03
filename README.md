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

1. Create a new **public** repository named `mt` on GitHub under `mahassan-v`.
2. From this folder:
   ```bash
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Source → Deploy from a branch → `main` / `/(root)`**.
4. Your site goes live at `https://mahassan-v.github.io/mt/`.

To use a custom domain, add a `CNAME` file with the domain name and configure your
DNS provider per GitHub's custom domain docs.
