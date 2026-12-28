# DocForge — Docs-as-Code Platform

> An interactive prototype of an end-to-end Docs-as-Code workflow. It shows how the platform would work. The editor and style linter are real, and the rest uses sample data. It is not a finished product.

![License](https://img.shields.io/badge/license-MIT-blue)
![Version](https://img.shields.io/badge/version-0.1-blue)
![Status](https://img.shields.io/badge/status-interactive%20prototype-orange)

## What This Project Demonstrates

DocForge is an interactive prototype of a **Docs-as-Code platform** — the kind of documentation infrastructure used by companies like Stripe, Vercel, and Cloudflare. It walks through the complete lifecycle of treating documentation as source code:

```
Markdown Source → Git Version Control → CI/CD Pipeline → Multi-Format Output → CDN Deploy
```

**[Open the live demo](https://sulagnasasmal.github.io/Documentation-Center-Platform/demo.html)**

### What Works and What Is Simulated

| View | What It Shows | Status |
|------|--------------|--------|
| **Dashboard** | Pipeline visualization, build history, project structure, content metrics | Sample data |
| **Editor** | Markdown editor with rendered preview and YAML frontmatter | Works, but doesn't save your text |
| **Content Map** | DITA-based topic taxonomy (Concept, Task, Reference, Tutorial, Troubleshoot) | Sample data |
| **Style Linter** | Structure and terminology checks on the document in the editor, with a score and line numbers | Works, using [dochealth](https://github.com/SulagnaSasmal/docforge-lint) in the browser |
| **Build Outputs** | Previews of HTML, PDF, OpenAPI, JSON, Postman, and changelog outputs | Sample previews |
| **Configuration** | `docforge.config.yml` with build, lint, and deploy settings | Sample settings |

The **Build** and **Deploy** buttons are simulated. They don't build or publish anything.

## Architecture & Principles

The prototype is designed around these documentation engineering principles. Vale, readability scoring, link validation, and the pipeline are the intended design, not working features:

### Content as Source Code
- Markdown files are the **single source of truth**
- YAML frontmatter provides structured metadata (topic type, audience, tags)
- All outputs (HTML, PDF, JSON) are **regenerable artifacts** from the source

### Topic-Based Authoring (DITA-Informed)
- **Concept** topics explain *what* something is
- **Task** topics explain *how* to do something (goal-first structure)
- **Reference** topics provide lookup information (API specs, parameters)
- **Tutorial** topics provide end-to-end guided learning
- **Troubleshooting** topics follow Problem → Cause → Solution patterns

### Quality Automation
- **Vale-based linting** enforces Microsoft Writing Style Guide rules
- Custom rules enforce task-first structure, progressive disclosure, and terminology consistency
- Readability scoring (Flesch-Kincaid) targets developer-friendly grade levels
- Automated link validation catches broken references

### CI/CD Pipeline
```
📝 Markdown → 🔀 Git/PR → ◉ Lint → ⚙ Build → 📦 Multi-Format → 🚀 Deploy
```

## Tech Stack

- **Frontend**: Vanilla HTML/CSS/JS (no build step)
- **Fonts**: Source Serif 4 (headings), Outfit (body), JetBrains Mono (code)
- **Design System**: Custom dark theme with warm amber accent
- **Markdown Renderer**: Custom lightweight parser (live preview)

## Quick Start

### Option 1: Open Directly
Open `demo.html` in any modern browser for the demo, or `index.html` for the landing page. No build step and no server.

### Option 2: GitHub Pages
1. Fork this repository
2. Go to **Settings → Pages → Deploy from main branch**
3. Your docs platform is live at `your-username.github.io/Documentation-Center-Platform`

### Option 3: Local Server
```bash
# Python
python3 -m http.server 8000

# Node.js
npx serve .
```

## Project Structure

```
Documentation-Center-Platform/
├── index.html              # Landing page
├── demo.html               # Interactive prototype
├── dochealth.js            # Style checker, built from the dochealth repository
├── docforge-platform.html  # Earlier version of the prototype
├── PRODUCT_SPEC.md         # Product specification and roadmap
├── README.md               # This file
└── LICENSE                 # MIT License
```

## Who This Is For

- **Technical Writers** demonstrating docs-as-code expertise
- **Documentation Teams** evaluating modern doc tooling approaches
- **Hiring Managers** looking at documentation engineering portfolios
- **Developers** exploring structured documentation practices

## Customization

The platform uses CSS custom properties for theming. Override any variable in `:root`:

```css
:root {
  --accent: #E8A84C;      /* Primary accent color */
  --bg-deep: #08090C;     /* Deepest background */
  --bg-base: #0E1015;     /* Base surface */
}
```

## License

[MIT](LICENSE): free for personal and commercial use.

---

*Built with care for the documentation engineering community.*

## Dark / Light Mode

The platform supports dark and light themes via a toggle button (◐ / ☀) in the top action bar. Theme preference persists in `localStorage`. System `prefers-color-scheme` is respected on first visit.

## Status

**Interactive prototype, version 0.1.** The interface is complete, but there is no backend.

Not built yet:

- Connection to a real GitHub repository
- Vale rules, readability scoring, and link checks
- Real build, PDF, and API outputs
- User accounts and saved documents

See the [product specification](PRODUCT_SPEC.md) for the plan.

To lint a whole documentation project from the command line, use [dochealth](https://github.com/SulagnaSasmal/docforge-lint). To update the copy used here, run `npm run build:browser` in that repository and copy `dist-browser/dochealth.js` into this one.

## Future Enhancements

- Convert to multi-file Next.js or Astro application for better maintainability
- Live Git integration (real commit history, branch switching)
- Persistent document storage (cloud backend)
- Multi-user collaboration mode
- Export to Confluence / Notion
