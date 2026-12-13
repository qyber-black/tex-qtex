# TeX - QTeX document classes and styles

Unified LaTeX package providing three document classes: **qbook** (book-based, for theses, dissertations, reports), **qarticle** (article-based, section-level only), and **qslides** (beamer-based, with the Qyber dark theme). All share the same options, typography, and layout via `qtex.sty`.

> SPDX-FileCopyrightText: 2026 Frank Langbein <frank@langbein.org>
> SPDX-License-Identifier: CC-BY-SA-4.0

## Checking a build

`latexmk` exits 0 with undefined references and with text running past
the margin, so a build that "succeeded" says nothing about either.
`make checklog` reads the logs instead and fails on undefined
references, and on overfull boxes at or above `OVERFULL_PT` (default
1.0pt -- microtype and ragged-right leave a scatter of sub-point
overruns that are invisible on the page):

    make checklog                 # all three examples
    make checklog OVERFULL_PT=5   # only the gross ones

`make check` runs it before the REUSE lint, so both gate together.

`scripts/checklog.py [-t PT] LOG...` runs it on any logs; it checks every
log before returning, so one bad log does not hide the state of the
others. It is a
script rather than a shell one-liner because `grep` on some systems is
`ugrep`, whose `-c` prints nothing rather than `0` when there is no
match -- indistinguishable from success in a pipeline.

## Classes

### qbook

Extends `book`. Use for theses, dissertations, long reports. Has `\frontmatter`, `\mainmatter`, `\backmatter`, chapters, appendices.

- `\title{...}`, `\author{...}`, `\degree{...}`, `\university{...}`, `\date{...}`
- `\maketitle{abstract text}` -- title page, optional copyright page, optional dedication, abstract, front lists (TOC, LOF, LOT, LOA, acronyms -- each printed only if non-empty)
- `\dedication{...}` -- right-aligned dedication page; in the preamble, `\maketitle` sets it after the copyright page, in the document it is set where it stands
- `\frontlists` -- TOC + conditional LOF/LOT/LOA + acronyms
- `\bib{basename}` -- bibliography with optional license section
- `\keywords{...}` -- printed at end of abstract
- `\license{SPDX-ID}`, `\copyrightholder{...}`, `\licenseyear{...}` -- copyright/license page and license section
- Page styles: `plain`; `chapter` (page number only, with a short thick bar and the chapter label hanging below the rule); `plainchapter` (the bar without a label)

### qarticle

Extends `article`. Use for papers and short documents. No front/main/back matter; sections only.

- `\author{Name}{Details}` -- multiple calls for multiple authors; details are free-form text (institution, e-mail, URL, ORCID)
- `\maketitle` -- article-style title block (title, author names separated by `\quad`, date)
- `\maketitlewithabstract{...}` -- shorthand: `\maketitle` + abstract block
- `\begin{abstract}...\end{abstract}` -- ruled abstract with optional keywords
- `\printauthors` -- prints full author details (name + details) as a section near the end
- `\bib{basename}` -- bibliography with optional license section
- `\keywords{...}`, `\license{SPDX-ID}`, `\copyrightholder{...}`, `\licenseyear{...}`

### qslides

Extends `beamer` (16:9, top-aligned). Uses the **qyber** beamer theme for layout and colours; fonts, citations, and general typography come from `qtex.sty` so slides match `qbook`/`qarticle`.

- `\title{...}`, `\subtitle{...}`, `\author{...}`, `\date{...}`
- `\license{SPDX-ID}`, `\copyrightholder{...}`, `\licenseyear{...}` -- copyright footer on the title slide
- `\slidesbib{basename}` -- load a `.bib` file; `\citep` and `\citet` produce inline markers with full references in a footer bar. Each key gets a footnote number, so the marker matches the footer entry; several keys and natbib's notes work (`\citep[see][p.~3]{a,b}` gives [see 1, 2, p. 3]; `\citet{a}` gives Author [1])
- `\slidesurls{...}` -- the URL shown in the header/footer bar right-hand box (room for one)
- `\setqyberauthorurl{url}` -- clickable author URL in the bar
- `\titlebox{...}` -- arbitrary content for the left pane in `titlesplit` layout
- `\emph{...}` -- theme-coloured emphasis (green); `\hi{...}` -- highlighted text (orange bg)
- `\footnote{text}` -- numbered footnotes rendered as a TikZ overlay bar at the slide bottom
- Layout helpers: `slidebox` (headerless content box, optional `[border]`), `twocolumns`/`leftcolumn`/`rightcolumn`, `\placebox[anchor]{x}{y}{w}{h}{content}` (positioned box in relative 0--1 units)
- Background layouts: `\setlayoutfull`, `\setlayoutleft`, `\setlayoutright`, `\setlayoutcorner`, `\setlayoutoverlay` first in a frame body set that frame's layout; between frames use `\setbeamertemplate{background}[layoutleft]` etc. (default `layoutfull`). `\setcornerleft`/`\setcornerright` choose the corner
- Block types: standard, `code`, `example`, `result`, `success`, `error`, `info` (each with its own colour)

#### qslides-only options

- `large` -- 17pt body text (default 12pt); bar heights scale accordingly. A frame then holds about half as much text: slides written for 12pt, the example among them, overflow
- `titlesplit` / `titlebasic` -- title page layout variant (split = left content pane + right text; basic = centred, default)
- Any beamer option is passed through (`aspectratio=43`, `handout`, `notes`, ...)

## Options (all classes)

| Category | Options | Default |
|---|---|---|
| Font | `sans`, `serif`, `hacker` | `sans` |
| Layout | `oneside`, `twoside` | `oneside` |
| Citation | `numeric`, `harvard` | `numeric` |
| Alignment | `raggedright`, `justified` | `raggedright` |
| Line spacing | `single`, `onehalfspacing`, `linespread115`, `linespread12` | `single` |
| Paragraph | `parskip`, `parindent` | `parskip` |
| Other | `fullwidth`, `italic`, `noobfuscate`, `obfuscate` | `noobfuscate` |

Override the acronym file: `\renewcommand{\qtexacronymfile}{yourfile.tex}` in the preamble.

## Shared commands

- `\epigraph{text}{attribution}` -- right-aligned quotation
- `\newthought{text}` -- small-caps opening for a new paragraph section
- `\cite` warns; use `\citep` or `\citet`
- `\version{...}` -- a revision identifying the source a PDF was built
  from, printed after the date on the title page of all three classes.
  Unset by default, in which case the date appears alone.

  To stamp the git commit, have the build write it and `\input` the
  result. LaTeX cannot obtain the hash itself: that needs `\write18`,
  which Overleaf disables. Reading `.git/HEAD` with `\openin` would work
  locally but cannot tell whether the tree is dirty, which is the part
  worth knowing. So:

  ```make
  gitinfo:
  	@printf '%% Auto-generated; do not edit, do not commit.\n' > gitinfo.tex
  	@printf '\\version{%s%s}\n' \
  	  "$$(git rev-parse --short HEAD 2>/dev/null || echo unknown)" \
  	  "$$(git diff --quiet 2>/dev/null || echo '-dirty')" >> gitinfo.tex

  paper: gitinfo
  	latexmk main.tex
  ```

  with `\InputIfFileExists{gitinfo.tex}{}{}` in the preamble and
  `gitinfo.tex` in `.gitignore`. Where the file is absent -- an Overleaf
  build, or a plain `latexmk` run -- the date stands alone.

- `\code{...}` -- typewriter text that may break after `.` `_` `-` `:` `/`
  without inserting a hyphen, for long identifiers such as
  `module.some_long_function`. Its argument is taken as a string, so `_`,
  `#` and other specials need no escaping and spaces are kept; the escaped
  forms `\_` `\#` `\%` `\&` `\$` `\{` `\}` give the same characters. It is
  never hyphenated. `\texttt` may also hyphenate, at any
  size and series (a `selectfont` hook enables the typewriter font's
  hyphen character), except under the `hacker` font option where the
  body font is already typewriter: there no word is hyphenated, but a line
  may still break at an explicit hyphen.
- `fullwidth`, `fullwidthfigure`, `fullwidthtable` environments. The
  `fullwidth` class option makes them overhang the margins; without it
  they are ordinary groups and floats, so a document compiles either
  way. `\setfullwidthoverhang{1.5cm}` changes the overhang from its
  2cm default -- the page has 2.5cm side margins, so 2cm leaves 5mm to
  the paper edge. A larger overhang is reduced, with one warning, so that
  full-width content always keeps 3mm to the paper edge. In
  `fullwidthfigure` and `fullwidthtable` the caption takes the width of
  the content, never less than the text width: a table that is wider
  than the text gets a caption as wide as the table, not as wide as the
  widened float. The float body is read as an argument to measure it, so
  it cannot contain verbatim material.

## Page layout

A4 with 2.5cm side margins (at 12pt about 88 characters a line in sans
and 83 in serif) and 2cm top and bottom; the running head and page
number sit in the top margin, 24pt above the text, and the foot is
empty. The head stands at the same height on every page: on a chapter's
first page it holds only the page number, with the chapter bar and
label hanging below the rule. A page left blank before a chapter in
two-sided layout is empty. The text height is a whole number of lines.

Line breaking: tolerance 1000 and 3em emergency stretch, so that a line
ends short (ragged right) or loosely spaced (justified) rather than
running into the margin before a long formula or identifier; pages end
where their text ends (`\raggedbottom`), also in two-sided layout. In
justified text, table cells, parboxes and minipages are still ragged
right. Inconsolata has no italic, slanted or small-caps shape: those use
the upright face, without warnings.

Floats are 12pt apart and 16pt from the text at the top or bottom of a
page, 12pt around an in-text float; a page of floats alone starts at the
top (LaTeX centres them); captions are 6pt from their figure
or table, with the label in bold and a full stop ("**Figure 1.** Text";
italic under `italic`). List items are a quarter line apart, paragraphs
within an item half a line. Chapters are numbered "1 Title", like
sections.

Figures are proportional in running text and tabular (all one width) in
tables (`tabular`, `tabularx`, `longtable`, tabularray's `tblr`), lists
of contents and formulas, where they must align.

References use `plainnat` with either citation style, so author-year
documents get the same reference list, with DOIs linked to doi.org and
entries 4pt apart. Dates (`\today`, the title pages' default included)
read "11 December 2026" without a language package and follow babel's
language with one ("11th December 2026" in British English).

The classes load no language package. The examples load
`\usepackage[british]{babel}` themselves, so a document chooses its own
language.

## Supported licenses

`\license{SPDX-ID}` resolves name and URL for: MIT, Apache-2.0, GPL-3.0-only, GPL-3.0-or-later, AGPL-3.0-only, AGPL-3.0-or-later, GFDL-1.3, CC-BY-4.0, CC-BY-SA-4.0, CC-BY-NC-4.0, CC-BY-NC-SA-4.0, CC-BY-NC-ND-4.0, CC-BY-ND-4.0, CC0-1.0, BSD-2-Clause, BSD-3-Clause, LPPL-1.3c. Unknown IDs fall back to the SPDX registry URL.

## Building the examples

From the package root:

```bash
make              # build all three examples (default: lualatex)
make qbook        # build examples/qbook/main.pdf only
make qarticle     # build examples/qarticle/main.pdf only
make qslides      # build examples/qslides/main.pdf only
make ENGINE=pdf   # use pdflatex (also: ENGINE=xe for xelatex)
make clean
make distclean
make wordcount    # word count for all three examples (via texcount)
make check        # checklog, then REUSE lint
make hacker-font  # generate obfuscated fonts (optional SEED=n)
make test         # build everything on three engines and check it (below)
make test-quick   # the documents only, without option variants
make test-options # make test, plus each document once per class option
```

### The examples

`examples/qbook` and `examples/qarticle` each begin with a user guide to
their class: options, structure, metadata, typography and layout. The
files in their `content/` folders then show the class at length, in real
English text rather than placeholder text, with the elements of a
technical document: running text with its punctuation, accents, numbers,
identifiers and footnotes, lists, mathematics and theorems, tables
(booktabs, siunitx, tabularx, longtable, tabularray, notes, a full-width
table), figures (images, subfigures, TikZ, pgfplots, float pages),
algorithms and program code, citations, acronyms, cross-references and
appendices. The two folders hold the same material, as chapters in
`qbook` and as sections in `qarticle`, so each can be copied on its own.
The packages it needs are loaded in `main.tex`, not by the class.
`examples/qslides` shows the slide class.

### Tests

`make test` (`scripts/test.py`) builds, each with pdfLaTeX, LuaLaTeX and
XeLaTeX, in `build/test`:

- the three examples;
- the qbook and qarticle examples with four other sets of class options (serif, hacker,
  two-sided, justified, `parindent`, `harvard`, `italic`, line spacing,
  `fullwidth`);
- a German document (babel `ngerman`, whose `"` shorthands meet the
  straight-quote handling) and, with LuaLaTeX, an obfuscated one.

A build fails if the log has an error, a warning, an overfull or
underfull box or a missing character, if the PDF uses a fallback font
(Computer Modern, Latin Modern Roman or Mono, TeX Gyre, DejaVu), if page
labels repeat (except in slides, where overlays share a number), if the
obfuscated text is readable, or if the engines produce different page
counts. Lines that break differently from pdfLaTeX are listed as notes:
see the engine section for why XeLaTeX tips some near-equal choices.
In justified text an underfull line next to long identifiers is noted
rather than failed; it has too few word spaces to stretch.

`make test-options` (`--options`) adds a build of each example for each
class option on its own (the class defaults otherwise), with pdfLaTeX; the
options are read from the classes' `\DeclareOption` lines. It leaves out
`obfuscate`, which has its own build, and `large` for the slides, whose
example is written for 12pt.

`--quick`, `--engines`, `--only NAME` and `--keep` (keep `build/test`)
narrow or keep a run.

## Structure

- `texmf/tex/latex/qtex/` -- LaTeX package and class files:
  - `qbook.cls`, `qarticle.cls`, `qslides.cls` -- document classes
  - `qtex.sty` -- shared package (options, fonts, layout, citations, glossaries, metadata, license handling)
  - `beamerthemeqyber.sty`, `beamerinnerthemeqyber.sty`, `beamerouterthemeqyber.sty`, `beamercolorthemeqyber.sty` -- Qyber beamer theme
  - `qtex-licenses.tex` -- full license texts for inline output
- `texcount.opt` -- macro/environment rules for `texcount` word counting
- `bin/texdep` -- emits the Makefile dependencies of a document (the files its
  `.log` says it actually read), so a rebuild triggers on a changed class,
  style or included figure. Perl, GPL-2.0-or-later; the one tool worth keeping
  from the retired `/opt/texmf` tree, moved here 29 Aug 2026. On `PATH` via
  `app` on any host that selects `tex-qtex`.
- `examples/qbook/`, `examples/qarticle/`, `examples/qslides/` -- the examples (see above)
- `scripts/build-hacker-font.py` -- build obfuscated fonts for the `obfuscate` option

## Engine support

Every style and engine uses one set of families: Source Serif 4 for
roman, Source Sans 3 for sans and Inconsolata zi4 for typewriter (the
`sourceserif`, `sourcesans` and `inconsolata` packages). The style only
chooses which is the body font. Mathematics takes its digits, operator
names and `\mathrm`, `\mathbf`, `\mathit`, `\mathsf`, `\mathtt` from
these families, with newtxmath letters under `serif` and newtxsf (sans)
letters under `sans` and `hacker`. Under LuaLaTeX and XeLaTeX the text
uses the OpenType versions through `fontspec` and mathematics the same
Type1 fonts as pdfLaTeX, so a document looks the same whichever engine
builds it (arXiv uses pdfLaTeX).

The engines also break lines and pages alike, which takes a few settings:
one word space after a sentence (`\frenchspacing`; the extra space after
a full stop differs between the Type1 and OpenType fonts); ragged2e's
stretch set in the body font; HarfBuzz shaping of Source Serif under
LuaLaTeX, whose default mode leaves out some of its kerning pairs (Source
Sans stays in that mode, where HarfBuzz would lose hyphenation points;
without HarfBuzz in luaotfload, before TeX Live 2020, Source Serif stays
there too, with a note in the log); the ellipsis glyph under pdfLaTeX;
no automatic letterspacing of small caps; and a fixed-width box for the
letterspaced phrase of `\newthought`. Hyphenation patterns must exist
for every language a document uses: pdfLaTeX has Latin built in,
LuaLaTeX only with babel's `latin` option.

TeX ligatures (`--`, `---`, ``` `` ```, `''`, ...) work on every engine,
and an ASCII `"` stays a straight quotation mark as in pdfLaTeX's T1
fonts (fontspec's `Ligatures=TeX` would turn it into a closing quote).
LuaLaTeX uses a font feature the package defines; XeLaTeX uses the
mapping `texmf/fonts/misc/xetex/fontmapping/qtex/qtex-text.tec` (source:
`qtex-text.map`, compile with `teckit_compile`). XeTeX looks for mappings
through `MISCFONTS`, not `TEXINPUTS`: an installed `texmf` tree is found
anyway, and the Makefile sets `MISCFONTS` for the examples. Without the
mapping XeLaTeX falls back to `Ligatures=TeX` and says so in the log.

What still differs is in the last bits of a width: pdfLaTeX's metric
files store about half the glyph widths one scaled point (1/65536pt)
short, and XeTeX rounds kerning a few scaled points differently. Where
two ways of breaking a paragraph are nearly equally good, that can tip
the choice, more often under XeLaTeX than LuaLaTeX.

- **LuaLaTeX** (default) -- also the only engine for font obfuscation,
  which uses its own fonts with `unicode-math` (loaded at the end of the
  preamble, after a document's `mathtools`). The obfuscated fonts cover
  Latin-1, Latin Extended-A and -B, combining accents, general punctuation,
  currency and letterlike symbols and the f-ligatures; fonts built by an
  older `build-hacker-font.py` cover Latin-1 only
- **pdfLaTeX** -- `fontenc`/`inputenc`; no obfuscation
- **XeLaTeX** -- via `fontspec`; no obfuscation

## License

LPPL-1.3c. See [LICENSE](LICENSE) and [LICENSES/](LICENSES/).
