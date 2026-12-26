# AGENTS.md

## Project overview

Single-file static portfolio site (`index.html`), served by GitHub Pages. No build system, package manager, tests, linting or CI.

## Structure

- `index.html`: the whole site. Sections: hero, research (graphs, language), experience, projects, leadership, about, contact.
- `photo-web.jpg`: compressed portrait used on the page and in link previews.
- `cv/`: the CV linked from the page. Edit `Sujal_Bajracharya_CV.tex`, then run `pdflatex` on it twice. Keep its facts the same as the page's, and leave out phone number and address because the repo is public.
- `photo.png` / `photo.jpg`: full-size originals, not loaded by the page.

## Key facts

- Plain CSS in one `<style>` block; no Tailwind or other framework. Fonts (Alegreya Sans, Source Sans 3) come from Google Fonts.
- The background network is drawn on `<canvas id="net">` by the script at the bottom of `index.html`. No libraries.
- Each section has a `data-focus` attribute naming a community. Scrolling moves the camera to that community.
- Colours: `--g-<community>` is used for the graph, `--t-<community>` is the darker version for text.

## Conventions

- All edits go directly into `index.html`.
- To add a project: add an `<article id="..." data-node="Name">`, add `'Name':['article-id']` to its community in `COMMUNITIES` (append `,1` to label it in the overview), and list its real connections in `LINKS`.
- Only add links to `LINKS` that are true. The page tells visitors that links between named nodes are real.

## No dev commands

Preview by opening `index.html` in a browser.
