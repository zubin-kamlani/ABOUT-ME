# Personal Portfolio — Zubin Kamlani

Single-page portfolio site for my mechanical / aerospace engineering work.

**Live at:** [zubin-kamlani.github.io/ABOUT-ME](https://zubin-kamlani.github.io/ABOUT-ME/)

Covers four completed projects (ShayBot combat robot, F1 data analysis, mouse trap car, escape room build), interests, leadership & community roles, and an active in-progress schlieren imaging rig for photographing Mach 2.0 shockwaves.

## Stack

- One self-contained HTML file (`index.html`, ~2.7 MB)
- CSS embedded in a `<style>` tag at the top
- All images embedded as base64 data URIs so the site works offline and can be shared as a single file
- Fonts loaded from Google Fonts (Fraunces + JetBrains Mono)
- No build step, no framework, no dependencies

## Running locally

Clone and open the file directly in a browser:

```bash
git clone https://github.com/zubin-kamlani/ABOUT-ME.git
cd ABOUT-ME
open index.html          # macOS
# or just double-click the file in Finder / File Explorer
```

Any modern browser works.

## Hosting on GitHub Pages

The repo is set up so GitHub Pages will serve `index.html` automatically.

1. Go to the repo on GitHub → **Settings** → **Pages** (left sidebar)
2. Under "Build and deployment" → **Source**, pick **Deploy from a branch**
3. Set **Branch** to `main` and folder to `/ (root)`, then **Save**
4. Wait 1–2 minutes. Refresh the Pages settings page, and a green banner will show the live URL

The URL will be:

```
https://zubin-kamlani.github.io/ABOUT-ME/
```

## Editing

The file is structured so a reader can find any section by its comment marker. Search for these to jump around:

- `<!-- ====== HERO ====== -->`
- `<!-- ====== SNAPSHOTS ====== -->`
- `<!-- ====== ABOUT ====== -->`
- `<!-- ====== PROJECTS ====== -->`
- `<!-- ====== INTERESTS ====== -->`
- `<!-- ====== CAMPUS INVOLVEMENT ====== -->` _(renders as Leadership & Community)_
- `<!-- ====== SKILLS ====== -->`
- `<!-- ====== IN PROGRESS ====== -->`
- `<!-- ====== FOOTER ====== -->`

CSS variables (colors, rule lines) live at the top of the `<style>` block.

## A note on how this was built

The site was built collaboratively with Anthropic's Claude across many rounds of copy edits, layout tweaks, and content decisions. All content, judgment calls, and technical work described in the projects are mine.

## Contact

- **Email:** zubin.kamlani@utexas.edu
- **LinkedIn:** [linkedin.com/in/zubin-kamlani](https://linkedin.com/in/zubin-kamlani)
