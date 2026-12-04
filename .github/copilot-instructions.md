# Copilot instructions

## Project overview

This repository is a static landing page for **pixelFogre**, a retro gaming review site. There is no application framework, build pipeline, package manifest, or server-side code.

- `index.html` owns page content and document structure. Use semantic HTML elements such as `header`, `nav`, `main`, `section`, `article`, `figure`, and `footer`.
- `styles.css` owns all visual presentation. The HTML `<head>` must load it with a stylesheet link.
- `images/` contains image assets. Reference assets by paths relative to `index.html`; keep alternative text descriptive.
- `test.js` is not loaded by the page and contains no configured test runner or test implementation.

## Build, test, and lint

There are no package scripts or build, test, or lint commands configured.

- Preview the site by opening `index.html` directly in a browser.
- For a local HTTP preview, any static file server may be used, but none is included in the repository.
- There is no single-test command because no test suite exists.

## Design and implementation conventions

- Build the retro gaming/pixel-game visual style using the existing `--color-*` variables in `:root` in `styles.css`; use them with `var(--color-...)` rather than adding duplicate hex values in component declarations.
- Keep the page in a dark theme. Do not replace or rename the established semantic variables without updating all usages.
- Do not add third-party libraries, frameworks, icon packs, fonts, or build tooling.
- Use classes sparingly. Prefer semantic elements and structural selectors; when a class is needed, give it a semantic purpose rather than naming it after a visual property or exact color.
- Keep CSS selectors reasonably broad and maintainable for this single-page layout. Avoid JavaScript when the requested behavior can be expressed entirely in HTML and CSS.
- Preserve meaningful heading hierarchy and ARIA relationships. When a section uses `aria-labelledby`, keep it paired with the matching heading `id`.
- Pair in-page navigation fragments with real element IDs. For example, `href="#projects"` must resolve to `id="projects"`.
- Do not use placeholder portfolio/contact details in completed page content unless the user has not supplied the intended value.
