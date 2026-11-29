# Curriculum Vitae

Latest PDF: https://ameypg-git.github.io/curriculum-vitae/cv.pdf (rebuilt on every push to `main`).

## Layout

| File | What it holds |
| --- | --- |
| `cv.tex` | Header (name, links) and the order of sections. Comment out an `\input` line to hide a section. |
| `cv-style.sty` | All formatting: 12pt Charter, margins, heading rules, and the macros below. |
| `sections/*.tex` | One file per section; content only. |

Sections, in order: `work`, `education`, `interests`, `publications`, `research-projects`, `achievements`,
`work-experience`, `organizational`, `talks`, `teaching`, `outreach`, `skills`, `references`.

## Adding things

Each item is one self-contained block. Copy a neighbouring one and edit it. Lists are newest first.

```latex
% sections/talks.tex -- invited talks, journal clubs, conferences attended
\talk{Seminar}{Talk title, or the seminar name if untitled}
  {Month Year, \textit{Series or institution}, Country (60~min).}

% sections/publications.tex
\pub{ABC27}{Authors with \me{Amey P. Gaikwad}. ``Title''. \arxiv{2701.00001}{hep-th}. Preprint. Jan. 2027.}

% sections/achievements.tex -- name, awarding body, year, paragraph description
\award{Name}{Awarding body}{Year}
  {Two to four lines on what the award is and how it is selected.}

% sections/research-projects.tex -- title, collaborators, years, paragraph
\project{Title}{with Collaborator}{2027}
  {What the question was, what was done, what came out. [ABC27]}

% sections/work.tex and education.tex
\entry{Institution, Role or Degree}{Optional second line}{Years}{%
  \begin{tightitems}
    \item Detail.
  \end{tightitems}}

% sections/work-experience.tex and organizational.tex
\expentry{Role, Department, Institution}{Years}{%
  \begin{expitems}
    \item What you did.
  \end{expitems}}

% sections/teaching.tex, outreach.tex, skills.tex
\item \textbf{Course or activity} (detail) \textit{Year}
```

To remove something, delete its block.

## Building

```bash
latexmk -pdf cv.tex
```

## Remotes

- `origin`: GitHub, the source of truth. A push triggers the build and updates the PDF link above.
- `overleaf`: Overleaf mirror for editing in the browser. Overleaf compiles `main.tex`, which just loads `cv.tex`. Pull from it before editing locally if changes were made there.
