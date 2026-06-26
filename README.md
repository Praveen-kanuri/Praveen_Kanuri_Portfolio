# Praveen Kumar Kanuri — Portfolio

Personal portfolio site for Praveen Kumar Kanuri, GenAI & AI Engineer / Senior Data Scientist.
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
│   └── resume/
│       └── Praveen_Kumar_Kanuri_Resume.pdf  # Downloadable resume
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

## Content status

All content — experience, projects, skills, certifications, and education — is sourced
directly from the resume at `assets/resume/Praveen_Kumar_Kanuri_Resume.pdf` and from
`linkedin.com/in/praveen-kanuri` / `github.com/Praveen-kanuri`. Project cards show an
employer + year attribution instead of repo links, since the featured work (OpsMate, CXO
Chatbot, OnboardIQ, Sage, Healthcare Claims Denial Reduction) is proprietary enterprise
software rather than open-source.

If you add public personal projects later, give them their own cards with real GitHub
links rather than reusing the employer-attribution pattern.

## Customization

- **Colors / design tokens** live at the top of `assets/css/style.css` under `:root`.
- **Sections** are independent `<section>` blocks in `index.html` — safe to reorder or remove.
- **Animations** use `IntersectionObserver` and respect `prefers-reduced-motion`.
