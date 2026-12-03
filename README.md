# James Ihima — Exhibition

An exhibition-style portfolio. Scroll down and the hall moves sideways; the animated James walks between rooms and stops at each brand.

## Put it on GitHub Pages

1. Create a new repository on GitHub (for example `james-ihima-portfolio`).
2. Upload everything in this folder, keeping the folders as they are:
   - `index.html`
   - `James_Samuel_CV.pdf`
   - `anim/` (the character animation sheets)
   - `work/` (all the brand work, team photos and site captures)
   - `.nojekyll`
3. In the repository, go to **Settings → Pages**, set **Source** to "Deploy from a branch", choose `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

To use your own domain, add it under **Settings → Pages → Custom domain**.

## What's where

| File or folder | What it is |
|---|---|
| `index.html` | The whole site: layout, case studies, animation code |
| `anim/` | Character video frames: idle, start, walk, stop, wave |
| `work/` | Brand work, website captures and team photos (WebP) |
| `James_Samuel_CV.pdf` | The file the "Download resume" buttons give visitors |

## Editing content

Brand walls and case studies are written in `index.html`, in the `BRANDS` list near the bottom. Each brand has its title, results, steps and gallery. To add a picture, put a `.webp` in `work/` and add its file name to that brand's `prints` (wall) or `gallery` (case study).

Fonts load from Google Fonts. Everything else is in this folder.
