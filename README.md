# Recipe Book

A LaTeX project for typesetting family recipes into a Lulu-ready 6" × 9" hardcover with bleed.

## Requirements
- TeX Live (full distribution recommended)
  ```bash
  # Ubuntu / Debian
  sudo apt install texlive-full latexmk
  ```
- `make`

## Build
```bash
make -C tex
```
The finished PDF is written to `tex/build/my-recipe-book.pdf`.

Run `make -C tex clean` to remove build artefacts.

## Lulu Production Notes
- Interior PDF exports at 6.25" × 9.25" (6" × 9" trim plus 0.125" bleed on three edges).
- Live content keeps a 0.5" safety margin from the trim, no extra gutter needed at ~40 pages.
- Fonts are embedded via `fontenc`/`inputenc`, and images should remain 300 PPI flattened.
