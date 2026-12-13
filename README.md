# Ada Chinda — Portfolio Website

My personal portfolio website, hosted on **GitHub Pages** at
[nyxkings.github.io/ada-chinda](https://nyxkings.github.io/ada-chinda/).

B.Tech Computer Science graduate (FUTA) based in Ibadan, Nigeria — data science
and data analysis, with a growing focus on machine learning and AI.

- GitHub: [github.com/nyxkings](https://github.com/nyxkings)
- LinkedIn: [linkedin.com/in/ada-chinda-455466264](https://www.linkedin.com/in/ada-chinda-455466264/)
- Email: chindaada63@gmail.com

## How it works

This is a plain static site — no build step, no framework. GitHub Pages serves
the files in this repository directly, so **every push to `main` updates the
live site** within a minute or two.

| File | What it is |
| --- | --- |
| `index.html` | All the page content: hero, about, projects, skills, experience, contact |
| `styles.css` | All the styling. Colours live in the `:root` variables at the top |
| `script.js` | Theme toggle, mobile menu, scroll animations |
| `assets/favicon.svg` | The browser-tab icon |
| `404.html` | Page shown for broken links |
| `.nojekyll` | Tells GitHub Pages to serve the files exactly as they are |

## Editing the site

Clone the repository (once):

```bash
git clone https://github.com/nyxkings/ada-chinda.git
cd ada-chinda
```

Preview it locally before pushing:

```bash
python3 -m http.server 8000
# then open http://localhost:8000 in your browser
```

Make your changes, then commit and push:

```bash
git add .
git commit -m "Update projects section"
git push
```

To get the latest version on another computer (or after editing on GitHub):

```bash
git pull
```

### Common edits

- **Add a project:** copy one of the `<article class="project-card">` blocks in
  the Projects section of `index.html` and change the text, tags and link.
- **Change colours:** edit the variables at the top of `styles.css`
  (`--accent` is the teal; `--amber` is the highlight colour). Dark-mode
  colours are in the `html[data-theme="dark"]` block right below.
- **Update skills or experience:** edit the matching section in `index.html` —
  each section is marked with a comment like `<!-- ================= SKILLS ================= -->`.

## Deployment

GitHub Pages is enabled for this repository (Settings → Pages), publishing
from the `main` branch, root folder. There is nothing else to deploy: pushing
to `main` is the deployment.
