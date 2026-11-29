# Curriculum Vitae

Latest PDF: https://ameypg-git.github.io/curriculum-vitae/cv.pdf (rebuilt on every push to `main`).

## Layout

| File | What it holds |
| --- | --- |
| `cv.tex` | Header (name, links) and the order of sections. Comment out an `\input` line to hide a section. |
| `cv-style.sty` | All formatting: fonts, margins, and the macros below. |
| `sections/*.tex` | One file per section; content only. |

## Adding things

Each item is one self-contained block. Copy a neighbouring one and edit it. Lists are newest first.

```latex
% sections/invited-talks.tex
\talk{Series or event}{\textit{Institution}, City}{Month Year}{60~min}{Talk title, or leave empty}

% sections/publications.tex
\pub{ABC27}{Authors with \me{Amey P. Gaikwad}. ``Title''. \arxiv{2701.00001}{hep-th}. Preprint. 2027.}

% sections/awards.tex and sections/schools.tex
\award{Name}{Awarding body}{Year}{One-line description, or leave empty}

% sections/research.tex, leadership.tex, education.tex
\entry{Bold title}{Second line, or leave empty}{Years}{%
  \begin{cvitems}
    \item What you did.
  \end{cvitems}}

% sections/conferences.tex and sections/teaching.tex
\item \dated{\textbf{Event}, Place}{Year}
```

To remove something, delete its block.

## Building

```bash
latexmk -pdf cv.tex
```

## Remotes

- `origin`: GitHub, the source of truth. A push triggers the build and updates the PDF link above.
- `overleaf`: Overleaf mirror for editing in the browser. Pull from it before editing locally if changes were made there.
