# Layout Specification: Classic Cookbook Recipe Spread

## 1. Page Format

| Property | Specification |
|-----------|---------------|
| **Trim size** | 7.5 × 9.25 in (or A4 scaled to same proportions) |
| **Margins** | Top 1.25 in, Bottom 1.0 in, Inside 0.75 in, Outside 0.75 in |
| **Header/footer** | Header shows section title (“Fish and Shellfish”) flush left; page number flush right |
| **Columns** | Single column, centered block, ragged right |

---

## 2. Typeface & Hierarchy

| Element | Font | Size | Weight / Style | Case | Alignment |
|----------|------|------|----------------|-------|------------|
| **Section header (“Fish and Shellfish”)** | Small caps serif (e.g. Adobe Garamond SC or Sabon SC) | 9 pt | Small caps | Uppercase | Centered |
| **Recipe title (“Stuffed Whole Squid…”)** | Classic serif (e.g. Garamond, Caslon, or Bembo) | 16 pt | Small caps | Title case | Centered |
| **Subhead (“Serves 6”)** | Same serif italic | 10 pt | Italic | — | Centered |
| **Ingredient group titles (“For the stuffing”, “The braising ingredients”)** | Same serif small caps | 10 pt | Small caps | — | Centered, separated by 6 pt space above and below |
| **Ingredients list** | Serif regular | 10 pt | — | Sentence case | Two justified columns, minimal leader dots, hanging indents |
| **Body text / method steps** | Serif regular | 10 pt | — | — | Justified, first-line indent 0.2 in |

---

## 3. Ingredient Layout

- Each ingredient block is **two columns**, divided evenly across the text width.
- Use **no bullet symbols**; align quantities flush left and ingredients flush right within the column (achieved via tab stops).
- Between groups (“For the stuffing” / “The braising ingredients”), insert **12 pt vertical space**.
- Keep metric–imperial duals inline with en dash (e.g., *6 whole squid with sacs 11–13 cm/4½–5 in long*).
- Maintain non-breaking spaces between quantity and unit (e.g., `125 g`).

---

## 4. Instructions / Method

- Numbered paragraphs (1., 2., 3.) in **hanging indent** style (numbers outdented 0.2 in).
- Paragraph spacing: 4 pt between steps.
- No blank line between numbered paragraphs unless changing from one phase (e.g., stuffing vs braising).
- Use **italic** for cross-references (“see page 335”).
- Maintain clear logical breaks rather than subheadings within the method.

---

## 5. Page Composition

- Each recipe should **begin at the top of a new page**.
- Leave at least **0.5 in white space** at bottom if the recipe ends mid-page (no crowding).
- If a recipe spans two pages, **repeat the header** but not the title; continue text seamlessly.
- Align titles and ingredient blocks **visually centered** on the vertical axis of the page (slightly higher than true center).

---

## 6. Color, Paper, and Printing

- **Monochrome** (black on cream or off-white uncoated paper).
- Recommended stock for tactile vintage effect: *60# uncoated natural white*.
- Avoid justified text gaps by using discretionary hyphens.
- No rules, boxes, or background tints—everything relies on white space and typographic hierarchy.

---

## 7. Example Flow (Template Logic)

```
SECTION HEADER (small caps)
[spacer 8 pt]
TITLE (small caps, centered)
[spacer 4 pt]
SERVES / YIELD line (italic, centered)
[spacer 10 pt]
SUBSECTION TITLE (“For the stuffing”)
[spacer 4 pt]
Ingredients (two columns)
[spacer 10 pt]
SUBSECTION TITLE (“The braising ingredients”)
[spacer 4 pt]
Ingredients (two columns)
[spacer 12 pt]
METHOD (numbered paragraphs)
```

---

## 8. File Setup (for InDesign or LaTeX)

- **Master page A**: includes running header and folio.
- **Paragraph styles**: create named styles  
  - `SectionHeader`, `RecipeTitle`, `ServesLine`, `SubsectionTitle`, `Ingredients`, `MethodStep`.
- **Tab stops**: in `Ingredients`, set one tab at 1.1 in (quantities) and one at 2.25 in (ingredients).
- **Baseline grid**: 14 pt baseline grid aligned to 10 pt body text for classic rhythm.
