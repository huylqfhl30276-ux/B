Design Report — Personal Web Portfolio

Author: Le Quang Huy

1. Objectives

- Transform a single-page portfolio into a structured multipage static site.
- Demonstrate visual consistency, responsive layouts, and clear content hierarchy.
- Avoid JavaScript; focus on semantic HTML and CSS for responsiveness.

2. Wireframes and Information Architecture

- Homepage: Hero area (tagline + intro) and featured projects grid.
- About: Bio, profile, and skills list.
- Projects: Cards with images, descriptions, and Details buttons.
- Contact: Email, phone, and social links.

Navigation is present on every page and uses a consistent order: Home, About, Projects, Contact. The active page is indicated by the `.active` class on the relevant nav link.

3. Design choices

- Color palette: deep slate background with a fresh accent green for CTAs and active states to ensure contrast and clear visual hierarchy.
- Typography: system sans stack for clarity and performance.
- Layout: CSS Grid for cards and two-column sections; Flexbox for the navbar. Breakpoints at 900px and 560px ensure good mobile scaling.

4. Accessibility and SEO

- Semantic tags (header, main, nav, footer) used across pages.
- Meta description and appropriate titles included on each page.
- Images include meaningful alt text where appropriate.

5. Testing

- Mobile testing: resize the browser to widths 375px (small phone), 768px (tablet), and 1200px (desktop). Layout adapts: card columns change from 3 → 2 → 1.
- Navigation: Links between pages are relative and tested by opening `index.html` and clicking links.

6. Files and submission

- All site files are in the repository root and `assets/` subfolders.
- Convert `report.md` to `report.pdf` for submission using Pandoc, VS Code "Print to PDF", or any Markdown-to-PDF tool.

7. Next steps (optional)

- Replace placeholder SVG images with screenshots or real project images.
- Add schema.org markup or Open Graph tags for richer previews.
- Add automated checks (linting) or unit tests for build steps if the site becomes more complex.
