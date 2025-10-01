# Agent Guide

## Project Context
- Repository holds digitized family recipes originally written on paper, now stored as Markdown files in `sources/`.
- Goal is to typeset a physical recipe book to print through lulu.com in novella size (5" × 8" / 127 mm × 203 mm).
- LaTeX will be used for production; TeX toolchain already installed locally.

## Desired LaTeX Layout (`tex/`)
```
tex/
├── main.tex              # Root LaTeX file (imports everything)
├── preamble.tex          # Styling, packages, custom commands
├── metadata.yaml         # Optional (title, author, date) if you want to template
├── content/
│   ├── 00-titlepage.tex  # Title page
│   ├── 01-intro.tex      # Preface / dedication
│   ├── 02-recipes/
│   │   ├── recipe1.tex
│   │   ├── recipe2.tex
│   │   └── ...
│   └── 99-backmatter.tex # Index, notes, colophon, etc.
├── images/
│   ├── recipe1.jpg
│   ├── recipe2.jpg
│   └── ...
├── art/
│   ├── cover.png         # Front cover artwork
│   └── flourishes/       # Decorative flourishes or dividers
├── build/                # Compiled PDFs, auxiliary files (gitignored)
│   └── my-recipe-book.pdf
└── Makefile              # For building: `make` → compiles to PDF
```

## Notes for Future Agents
- Keep content in ASCII unless the source material already uses other characters.
- Respect any existing changes; never revert user modifications without explicit instruction.
- Prefer `rg` for searches; shell commands should set `workdir` explicitly when executed through the CLI harness.
