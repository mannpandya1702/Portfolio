# Mann Pandya — Portfolio

A fast, animated, single-page portfolio for **Mann Pandya**, AI Systems Engineer.

**Live sections:** Hero (live neural-network canvas) · Stats · About (terminal card) · Experience timeline · Award-winning projects · Skills · Hackathon awards · Contact.

## Tech
- Zero-dependency **vanilla HTML / CSS / JS** — no build step, loads instantly.
- Futuristic OLED-dark design system (deep-space navy, cyan→violet gradient), built with the `ui-ux-pro-max` design skill.
- Animated neural-network background, typewriter role rotator, scroll reveals, count-up metrics, 3D card tilt, custom cursor.
- Fully **responsive**, **accessible** (semantic HTML, focus states, `prefers-reduced-motion`), and **SEO-ready** (Open Graph + JSON-LD `Person` schema).

## Structure
```
index.html              # markup + SEO + structured data
assets/css/style.css    # design system + all styling
assets/js/main.js       # animations & interactions
assets/img/             # favicon + social cover
assets/resume/          # downloadable CV
.nojekyll               # serve assets/ as-is (no Jekyll processing)
```

## Deploy (GitHub Pages)
This site deploys straight from the `main` branch — no build step.

1. Repo **Settings → Pages**.
2. **Build and deployment → Source → Deploy from a branch**.
3. Branch: **`main`** · folder **`/ (root)`** → **Save**.
4. Wait ~1 min → live at **https://mannpandya1702.github.io/Portfolio/**

`index.html` is at the repo root and `.nojekyll` ensures the `assets/` folder is served verbatim, so it works with zero configuration.

## Local preview
```bash
python3 -m http.server 8080   # then open http://localhost:8080
```

## Contact
- ✉ mann.pandya.18@gmail.com
- LinkedIn: https://www.linkedin.com/in/mannpandya-2b5bb2252
- GitHub: https://github.com/mannpandya1702
