# Praveen Kumar Kanuri — Portfolio

Personal portfolio site for Praveen Kumar Kanuri, Generative AI Engineer & Senior Data Scientist.
Built as a static site (no build step, no framework) and deployed via GitHub Pages.

🔗 Live site: `https://<your-github-username>.github.io/Praveen_Kanuri_Portfolio/`

## Structure

```
.
├── index.html              # Single-page site: hero, about, experience, projects,
│                            #   skills, certifications, education, contact, footer
├── assets/
│   ├── css/style.css        # Design tokens, layout, responsive rules, animations
│   ├── js/main.js            # Mobile nav, scroll-spy, scroll-reveal, back-to-top
│   ├── img/
│   │   ├── profile.jpg       # Hero photo
│   │   └── favicon.svg        # Site favicon (PK monogram)
│   └── resume/               # Add your resume PDF here (see "Content to add" below)
├── _config.yml              # Jekyll site metadata (title/description)
├── .nojekyll                # Tells GitHub Pages to serve files as-is, skipping Jekyll build
└── README.md
```

## Running locally

No build tools required. Either:

- Open `index.html` directly in a browser, or
- Serve it locally for accurate relative-path behavior:

  ```bash
  python -m http.server 8000
  # then visit http://localhost:8000
  ```

## Deployment

This repo is configured for GitHub Pages out of the box:

1. Push to the `main` branch.
2. In the repo settings, enable **Pages** → **Deploy from branch** → `main` / `/ (root)`.
3. The site will be available at `https://<username>.github.io/<repo-name>/`.

`.nojekyll` ensures GitHub Pages serves the static files directly without running them through Jekyll.

## Content still to add

The page structure, design, and copy are complete, but a few personal details are
intentionally left as placeholders (marked with `<!-- TODO -->` comments in `index.html`)
rather than invented:

- [ ] **Resume PDF** — add the file at `assets/resume/Praveen_Kumar_Kanuri_Resume.pdf`
- [ ] **GitHub URL** — replace the placeholder `href="#"` on the "View GitHub" buttons
- [ ] **LinkedIn URL** — replace the placeholder `href="#"` on the "View LinkedIn" buttons
- [ ] **Per-project GitHub links** — add real repo links on each project card
- [ ] **Experience details** — confirm exact job titles, employment dates, and achievement
      metrics for each company (Vanguard, Dish Network, FIS, Citizens Bank, Wells Fargo, IKS Health)
- [ ] **Certifications** — replace the 3 placeholder cards with real certifications
- [ ] **Education** — replace the placeholder card with your real degree(s)

## Customization

- **Colors / design tokens** live at the top of `assets/css/style.css` under `:root`.
- **Sections** are independent `<section>` blocks in `index.html` — safe to reorder or remove.
- **Animations** use `IntersectionObserver` and respect `prefers-reduced-motion`.
