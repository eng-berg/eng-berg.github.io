# eng-berg.github.io

Personal site for Mohamed Helmy, data analyst. Plain HTML and CSS, no build step, so GitHub Pages serves it as-is.

## Files

- `index.html` — one-page portfolio: hero, about, five projects, skills, contact.
- `cv/index.html` — full CV as a web page, print-friendly (A4, two pages when printed).
- `cv/Mohamed_Helmy_CV.pdf` — the PDF CV, linked from the Download buttons.
- `assets/styles.css` — all styling, including the dark-mode and print rules for the CV page.
- `assets/fonts/inter-latin.woff2` — the Inter font, self-hosted so the site makes no external requests.
- `.nojekyll` — tells GitHub Pages to serve the files as they are.

## Deploy to GitHub Pages

This folder is the repository root. To publish at `https://eng-berg.github.io`:

```bash
git init
git add .
git commit -m "Portfolio site"
git branch -M main
git remote add origin https://github.com/eng-berg/eng-berg.github.io.git
git push -u origin main
```

Then in the repository on GitHub: Settings → Pages → Source "Deploy from a branch" → branch `main`, folder `/ (root)` → Save. The site appears at `https://eng-berg.github.io` within a minute or two.

If the repository is named anything else, the site publishes at `https://eng-berg.github.io/<repo-name>/` instead, and the links between pages still work because they are relative.
