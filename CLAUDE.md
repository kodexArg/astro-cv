# astro-cv

CV/Resume site for **Gabriel Cavedal** built with Astro.
Replaces the existing SvelteKit CV at https://kodexarg.github.io/cv.

## Project Goals

- Rebuild the CV as a modern Astro static site
- Deploy to GitHub Pages at `kodexarg.github.io/astro-cv` and `kodexarg.github.io/cv`
- Content-driven architecture (data in structured files, not hardcoded in components)
- Multi-agent AI development workflow from day one

## Tech Stack

- **Framework:** Astro (static output)
- **Styling:** Tailwind CSS 4
- **Fonts:** Oswald (headings), Source Sans Pro (body), Lato (general)
- **Icons:** Font Awesome 6 or Astro Icon
- **Deployment:** GitHub Pages via GitHub Actions

## Design Reference

Preserve the visual identity of the original CV:
- Two-column layout (Fibonacci ratio: 5/13 sidebar, 8/13 main)
- Color palettes: "mate" (green-gray: #f0f2f0 to #161a15) and "pullover" (earth/brown: #f0eeed to #15120f)
- Fixed gradient background (#B8BAB7 to mate-300), A4-paper container with shadow
- Interactive: maximize toggle, sidebar toggle, collapsible skill tree
- Print-ready CSS
- Responsive: auto-maximize < 1024px, hide sidebar < 768px

## Content Structure

All CV data lives in `src/data/` as structured files (JSON/YAML/TS):
- `profile.ts` - Name, title, contact links, about me
- `experience.ts` - Work history
- `education.ts` - Degrees, technical school, Platzi certifications
- `skills.ts` - Full hierarchical skill tree (3 levels)
- `projects.ts` - All 12+ projects with metadata

## Architecture

```
src/
  data/           # Structured CV content
  components/     # Astro/framework components
  layouts/        # Page layouts
  pages/          # Routes
  styles/         # Global CSS, Tailwind config
public/
  gabriel-cavedal.jpg
  favicon.png
```

## AI Development Workflow

This project uses multiple Claude Code agents for parallel development:
- Feature branches per component/section
- Agents work in isolated worktrees when possible
- Main context coordinates and reviews

## Build & Dev Commands

```bash
npm run dev       # Dev server
npm run build     # Production build
npm run preview   # Preview production build
```

## Deployment

GitHub Actions workflow builds and deploys to GitHub Pages on push to `main`.
The site must be accessible at both:
- `https://kodexarg.github.io/astro-cv`
- `https://kodexarg.github.io/cv` (redirect or dual deploy)

## Development Plan

### Phase 0: Foundation (current)
- [x] Create GitHub repo
- [x] Write CLAUDE.md
- [ ] Initialize Astro project with Tailwind CSS
- [ ] Set up project structure and data files
- [ ] Port all CV content from SvelteKit components to structured data

### Phase 1: Core Components
- [ ] Layout component (two-column Fibonacci, A4 paper, gradient background)
- [ ] Sidebar: Avatar + Skill tree (collapsible 3-level dropdown)
- [ ] Main: Title, Contact, AboutMe, Line separator
- [ ] Main: WorkExperience, Education (with expandable certs), Projects
- [ ] Footer
- [ ] Interactive controls (maximize, sidebar toggle)

### Phase 2: Polish
- [ ] Typography and color matching with original
- [ ] Print CSS
- [ ] Responsive behavior
- [ ] Accessibility (ARIA labels, keyboard nav)
- [ ] Animations/transitions

### Phase 3: Deployment
- [ ] GitHub Actions workflow for Pages
- [ ] Configure dual URL access (astro-cv + cv)
- [ ] Verify production build
- [ ] DNS/redirect setup if needed

### Phase 4: Enhancements (post-launch)
- [ ] i18n (Spanish/English toggle)
- [ ] Dark mode
- [ ] PDF export
- [ ] Performance optimization
