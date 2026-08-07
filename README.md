# samreen85.github.io

Personal portfolio site for **Samreen Malik** — AI/ML Engineer working on LLM systems, RAG pipelines, AI agents, and computer vision.

**Live:** https://samreen85.github.io

## About

Single-page portfolio, hand-written. No build step, no dependencies, no external requests — one `index.html` with inline CSS and a small theme-toggle script.

- Light/dark theme, following the OS preference with a manual override persisted to `localStorage`
- Responsive down to 360px
- Respects `prefers-reduced-motion`; skip link and visible focus states
- Open Graph / Twitter card metadata and JSON-LD `Person` schema for link previews and search

## Structure

```
index.html              # the whole site — markup, styles, theme script
Samreen_Malik_CV.pdf    # résumé, linked from the hero and footer
og-image.png            # 1200x630 social preview image
```

## Local development

No tooling required. Open `index.html` in a browser, or serve it:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Deployment

Served by GitHub Pages from the `main` branch. Pushing to `main` publishes.

## Contact

- Email — samreenm846@gmail.com
- LinkedIn — https://www.linkedin.com/in/samreen-malik-436a02249
- GitHub — https://github.com/Samreen85
