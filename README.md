# Personal academic website

A plain HTML/CSS site with no build step, ready for GitHub Pages.

```
index.html          ← all content (about, papers, slides)
style.css           ← look & feel (accent color is --accent at the top)
images/photo.jpg    ← your headshot (about 4:5 portrait)
files/cv.pdf        ← your CV
files/papers/*.pdf  ← papers
files/slides/*.pdf  ← slides
```

## Editing
- Replace every "Your Name", the bio, the advisors and the links in `index.html`.
- To add a paper, copy one `<article class="paper">…</article>` block and edit it.
- Drop PDFs into `files/` using the file names the links point to (or change the links).
- To update your CV, overwrite `files/cv.pdf` and push. The link stays the same.

## Publishing on GitHub Pages (one time)
1. Create a GitHub account if you don't have one. Your site will be at
   `https://USERNAME.github.io`.
2. Create a new **public** repository named exactly `USERNAME.github.io`.
3. From this folder, run:
   ```
   git init
   git add .
   git commit -m "Initial website"
   git branch -M main
   git remote add origin https://github.com/USERNAME/USERNAME.github.io.git
   git push -u origin main
   ```
4. On GitHub go to the repo → **Settings → Pages**, set Source = "Deploy from a branch",
   Branch = `main`, folder `/ (root)`. The site goes live within a minute or two.

## Updating later
```
git add .
git commit -m "Update CV"
git push
```

Optional: you can buy a custom domain (e.g. `yourname.com`) and set it under Settings → Pages.
