# Recipe Book

A LaTeX project for typesetting family recipes into a 5" × 8" booklet ready for Lulu printing.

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
