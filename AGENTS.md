# Repository Guidelines

## Project Structure & Module Organization
- Recipes stay in `sources/markdown/*.md`; photos live under `sources/photos/`.
- LaTeX book files are under `tex/` (main driver `main.tex`, shared config in `preamble.tex`, chapter files in `content/`).
- Built PDFs and aux files land in `tex/build/` (gitignored). Keep new images in `tex/images/` once finalised for inclusion.

## Build, Test, and Development Commands
- `make -C tex` — compile the full book with `latexmk`; output `tex/build/my-recipe-book.pdf`.
- `make -C tex clean` — drop aux artefacts before committing or when TeX caches misbehave.
- `latexmk -pdf -outdir=tex/build tex/main.tex` — alternate direct call for debugging compilation.

## Coding Style & Naming Conventions
- Markdown: title each recipe with `# Recipe Name`; keep headings and lists in plain ASCII.
- LaTeX: use two-space indentation for environments; wrap long lines at ~100 chars for readability.
- Assets: name images with lowercase-kebab (e.g., `lemon-drizzle-hero.jpg`); prefer 300 PPI flattened JPEG/PNG matching print size.

## Testing & Proofing Guidelines
- No automated tests; proof by compiling the PDF and visually checking layout, image placement, and page breaks at 100% zoom.
- For major layout edits, run a fresh `make -C tex clean && make -C tex` to ensure reproducible builds.

## Commit & Pull Request Guidelines
- Follow short, imperative commit subjects (e.g., `Add lemon drizzle recipe`, `Refine preamble spacing`).
- Limit each PR to one focused change set; include before/after screenshots or PDF page references when altering layout or imagery.
- Mention related recipe files or assets in the PR description so reviewers can trace changes quickly.
