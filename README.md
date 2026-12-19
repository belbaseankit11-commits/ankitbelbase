# Ankit Belbase: academic website

A static, single-page academic portfolio (HTML, CSS and a little JavaScript). No build step and no third-party dependencies, so it works as-is on GitHub Pages.

## Structure

```
index.html            Page content
favicon.svg           Favicon
css/style.css         All styling
js/main.js            Mobile menu and active-section highlighting
assets/
  Ankit_Belbase_CV.pdf   Downloadable CV
  img/                   Portrait (two sizes) and apple-touch icon
.nojekyll             Tells GitHub Pages to serve files as they are
```

All paths are relative, so the site works under a project URL such as `https://USERNAME.github.io/REPOSITORY/`.

## Deploy on GitHub Pages

1. Create a new repository on GitHub (for a root address use `USERNAME.github.io`, otherwise any name).
2. Upload the contents of this folder to the repository root, or push them:
   ```
   git init
   git add .
   git commit -m "Add academic website"
   git branch -M main
   git remote add origin https://github.com/USERNAME/REPOSITORY.git
   git push -u origin main
   ```
3. In the repository, open **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select branch `main` and folder `/ (root)`, then **Save**.
4. After a minute or two the site is live at `https://USERNAME.github.io/REPOSITORY/`.
5. Replace `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/` in the `<link rel="canonical">` tag of `index.html` with your real URL.

## Before publishing: things to check

- **LinkedIn and GitHub:** no URLs were supplied, so they are left out. In `index.html`, uncomment the marked lines (in the home links and in the Contact section) and add your URLs.
- **Co-authored papers:** the CV lists only the first author followed by "et al." for four papers. Replace "Yun, **Belbase**, et al." (and the equivalent lines) with the full author lists from the publisher pages. Add volume and article numbers where available.
- **Paper status:** all five journal papers are marked "Published" because the CV gives final DOIs. Change the label if any of them is not yet in print.
- **Privacy:** the website does not show your phone number or your referees' details, but the CV PDF does. Use a shortened PDF for the website if you prefer.
- **Dates:** the MS and consultant positions are shown with end dates from the CV. Update them if your situation changes.

## Updating content

Everything lives in `index.html`. To add a publication, copy an existing `<li>` inside the `pub-list` and edit the title, authors, venue and DOI. Put the newest year first.
