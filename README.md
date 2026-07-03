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
index.html                    # markup + SEO + structured data
assets/css/style.css          # design system + all styling
assets/js/main.js             # animations & interactions
assets/img/                   # favicon + social cover
assets/resume/                # downloadable CV
.github/workflows/deploy.yml  # auto-deploy to GitHub Pages on push to main
```

## Deploy (GitHub Pages)
**Option A — GitHub Actions (included):** merge to `main`; the workflow builds and deploys automatically. In **Settings → Pages**, set *Source: GitHub Actions* if it isn't already.

**Option B — Deploy from a branch:** Settings → Pages → *Deploy from a branch* → `main` / root. `index.html` lives at the repo root, so it works with no config.

## Local preview
```bash
python3 -m http.server 8080   # then open http://localhost:8080
```

## Contact
- ✉ mann.pandya.18@gmail.com
- LinkedIn: https://www.linkedin.com/in/mannpandya-2b5bb2252
- GitHub: https://github.com/mannpandya1702
