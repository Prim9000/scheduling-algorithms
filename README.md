# CPU Scheduling Visualiser

Two static, dependency-free pages for teaching CPU scheduling (FCFS, SJF, SRTF, Round Robin) at A Level Computer Science.

| Page | Path | Purpose |
|------|------|---------|
| Landing | `/` | Links to both pages |
| Animation | `/animation/` | Animated slides: queue-up animation, then a step-by-step Gantt chart |
| Exercise | `/exercise/` | Random practice questions, drag-and-drop Gantt builder, instant marking |

## Run locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# http://localhost:8000/
```

## Deploy

Pushing to `main` deploys the site with GitHub Pages via `.github/workflows/pages.yml`.
In the repository go to **Settings → Pages → Build and deployment → Source: GitHub Actions** (one-time setup).

## Structure

```
.
├── index.html            landing page
├── animation/index.html  animated slides
├── exercise/index.html   practice exercise
├── .github/workflows/pages.yml
└── .nojekyll
```
