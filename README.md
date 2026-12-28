[README.md](https://github.com/user-attachments/files/30753293/README.md)
# Professor Muthu Ramachandran — academic website

A static site built from the 2026 curriculum vitae. No build step, no
dependencies, no tracking.

## Publishing this on GitHub Pages

1. Create a new repository called **`mycv`** and make it public.
2. Upload everything in this folder to the repository root:
   `index.html`, `README.md`, `.nojekyll` and the `assets` folder.
3. Go to **Settings → Pages**. Under *Build and deployment*, set
   *Source* to **Deploy from a branch**, branch **main**, folder **/ (root)**.
4. Wait two or three minutes. The site appears at
   **https://muthuuk.github.io/mycv/**

Your existing site at `muthuuk.github.io` is untouched — this sits
alongside it as a separate project site.

## Editing the diagrams

All six diagrams are **editable SVG** in `assets/`. Open any of them in
Inkscape, Illustrator, Figma or a text editor — the text is real text,
not outlines, so it can be corrected without redrawing.

| File | Shows |
|---|---|
| `impact_snapshot.svg` | Five headline figures and the assessor credential |
| `trust_vmodel.svg` | The trust model on the V-shaped AI life cycle |
| `research_output.svg` | Radial chart of output by type, h-index at the centre |
| `research_themes.svg` | Four research themes with sub-areas |
| `teaching_methods.svg` | Six methods radiating from Neural Pathway Based Learning |
| `career_timeline.svg` | Forty years from DRDL to UNISA |

Label sizes are set to 12pt and 14pt throughout. To regenerate them from
source, run `sitefig.py` (kept alongside this project).

## Editing the content

Everything is in `index.html`, in plain HTML with commented section
markers (`<!-- ══ RESEARCH ══ -->` and so on). Change the text directly.
Colours and type are in `assets/style.css` as CSS custom properties at
the top of the file.

## Structure

```
index.html          the whole page
assets/style.css    all styling
assets/*.svg        six editable diagrams
.nojekyll           tells GitHub Pages to serve files as-is
```
