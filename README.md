# O'Connell's Family Recipes

![The cover and the Lemon Roast Chicken spread](docs/hero.jpg)

When I left for college, my mum wrote twelve recipe cards for the meals I grew up on. This repo transcribes them and typesets them into a small linen-wrap hardcover, printed through Lulu.

It's set in LaTeX, using the `memoir` class and EB Garamond. Each recipe gets a spread: an illustration on the left and the recipe on the right. I made the illustrations from photographs, Midjourney and Photopea.

## The printed book

<p>
  <img src="docs/printed-spread.jpg" width="32%" alt="Printed copies on a table, one open at Easy Chocolate Cake">
  <img src="docs/printed-contents.jpg" width="32%" alt="The contents page of a printed copy">
  <img src="docs/printed-index.jpg" width="32%" alt="The index of a printed copy">
</p>

## Inside

From card to page:

![The handwritten card for Sugar-Crunch Fruit Cake beside its typeset page](docs/card-to-page.jpg)

![Brownies](docs/spread-brownies.jpg)

![Lemon Drizzle Cake](docs/spread-lemon-drizzle.jpg)

![Pizza](docs/spread-pizza.jpg)

| Breads and bakes | Family dinners | Pantry staples |
| --- | --- | --- |
| Sugar-Crunch Fruit Cake | Chicken Curry | Soup Base |
| Scones | Lemon Roast Chicken | Red Onion Marmalade |
| Easy Chocolate Cake | Pizza | |
| Brownies | Pork & Apple Casserole | |
| Lemon Drizzle Cake | Lasagne | |

There's also a foreword, a contents page and an index.

## Build

You need TeX Live with `latexmk`, and `make`.

```bash
# Ubuntu / Debian
sudo apt install texlive-full latexmk

make -C tex          # writes tex/build/my-recipe-book.pdf
make -C tex clean    # removes build artefacts
```

## Layout

```
sources/markdown/    the recipes, transcribed from the cards
sources/photos/      photos of the original cards
tex/main.tex         the book, front to back
tex/preamble.tex     page size, margins, type and the recipe macros
tex/content/         front matter, the twelve recipes and back matter
tex/art/             the illustrations
docs/                images for this README
book-cover.pdf       the full cover wrap (book-cover.psd is the source)
```

A recipe in `tex/content/02-recipes/` is built from a few macros defined in `preamble.tex`: `ingredientgroup` and `\ingredient` for the two-column ingredient lists, `recipesteps` for the method, and `\recipenote` for asides.

## Printing

- The trim size is 5.5 × 8.5 in. The interior PDF is 5.625 × 8.75 in, adding 0.125 in of bleed at the top, bottom and outside edge.
- The safety margins are set in `tex/preamble.tex`.
- Fonts are embedded. Images should be 300 PPI and flattened.
- [`lulu_publish_guide.md`](lulu_publish_guide.md) has Lulu's requirements for this binding and paper.
