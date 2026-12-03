# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/).
Versioning is done using [Calendar Versioning](https://calver.org/).

## [2026-12-03]

### Changed

- Chapter heads are set with KOMA-Script's own means (class option `chapterprefix=true`); a long chapter title may now be hyphenated, and the head starts slightly higher on the page.
- A shorter footer for a chapter is set with `\chapter[head=Short title]{Long title}`; `\setchapterfooter` and `\resetchapterfooter` were removed.

### Fixed

- In the table of contents and the lists of figures and tables, the page number is a link, too.

## [2026-11-20]

### Added

- `\TODO{...}` marks a TODO, `\FIXME{...}` an important one, and `\CITE{...}` a claim that still needs a citation.
- The LaTeX hints contain an example of a table set with [tabularray](https://ctan.org/pkg/tabularray).
- The README explains how to prepare the print version: front matter, interior, cover, and spine, based on the requirements of BoD – Books on Demand.

### Changed

- The line numbers of code listings are not copied along with the code (in PDF viewers that support it, such as Acrobat, Evince, and Okular).
- TODOs are set with [zebra](https://ctan.org/pkg/zebra): `\todo{...}` is a short note in the text with a numbered symbol in the margin, and all open notes are listed at the end of the document. `\usepackage[final]{zebra}` hides them for the final version.
- Chapter heads show a small gray "Chapter N" line, the title, and a thin gray rule below. The previous head with the number in a gray box is kept as commented-out alternative in the preamble.
- Definitions are set on a light gray background with a bar on the left.
- The dot leaders in the table of contents and the lists of figures and tables are light gray.
- The table written in Markdown has its caption above the table, as all other tables.
- The lists of figures, tables, listings, definitions, and abbreviations are at the end, after the bibliography and the appendices.
- TODOs (`\todo{...}`) are shown as a titled box in the text (package `todonotes`) instead of a PDF comment that only shows "TODO!".
- The progress bars are hidden by default; `\showprogresstrue` in the preamble shows them.
- The list of abbreviations is titled "List of Abbreviations" and uses the more compact style `index`.
- The example date the links were last followed is in 2027.
- The introduction states in a TODO that the chapter structure is only an example to be agreed on with the supervisor.

### Fixed

- The example figures in the chapters show a placeholder image instead of only a caption.
- Unnumbered chapters such as the abstract no longer show "Chapter 0", and chapter titles are not hyphenated.

## [2026-11-04]

### Changed

- The `Update Files` workflow generates all variants in one job and pushes one commit instead of one per variant.

### Fixed

- `minted` listings use the same font size as `listings` ones (`\small`) instead of the text size.

## [2026-11-03]

### Added

- writing hints from the ISTE fork of the thesis template: how to document the literature search (search engines, keywords, inclusion criteria; JabRef for the papers), an explicit contribution paragraph, who benefits and lessons learned in the conclusion, and the Goal Question Metric approach and the case-study checklist of Runeson and Höst in the evaluation. [scientific-thesis-template#70](https://github.com/latextemplates/scientific-thesis-template/issues/70)
- README FAQ on the continuous page numbering (ISO 7144) and the generator flag `--pagenumbering=roman` for roman numerals in the front matter. [scientific-thesis-template#69](https://github.com/latextemplates/scientific-thesis-template/issues/69)
- README: FAQ on including an SVG file (one-time Inkscape conversion to PDF, the `svg` package and its constraints). [scientific-thesis-template#122](https://github.com/latextemplates/scientific-thesis-template/issues/122)
- Tables: example of a wide table scaled to the text width with [adjustbox](https://ctan.org/pkg/adjustbox) (`max width=\textwidth`, scales only if too wide), with a hint when to prefer `tabularx` or a landscape page instead. [scientific-thesis-template#80](https://github.com/latextemplates/scientific-thesis-template/issues/80)
- pdfLaTeX, `listings`: the `literate` table that maps UTF-8 characters in listings covers more characters (ñ, Ø, ý, ł, Czech, Polish, and Turkish letters, €, £, §, °, µ, …, dashes, and quotes); README FAQ on the error "Invalid UTF-8 byte sequence (`\lst@EC`)" and how to add a character. LuaLaTeX needs no table. [scientific-thesis-template#9](https://github.com/latextemplates/scientific-thesis-template/issues/9)
- [ChkTeX](https://ctan.org/pkg/chktex) lint: `make chktex` and the job `chktex` of the `Check` workflow check the main file and the chapters for typographic and syntax issues. `.chktexrc` turns off the four warnings that do not fit the template (listed there with the reason) and accepts a spaced en dash, so no `-n` options are needed; a single line is excluded with `% chktex <number>` at its end. [scientific-thesis-template#108](https://github.com/latextemplates/scientific-thesis-template/issues/108)
- LuaLaTeX: no line break after a one-letter word such as "a" or "I" (`\suppressonecharbreak` of [chickenize](https://ctan.org/pkg/chickenize)); pdfLaTeX is unaffected. [scientific-thesis-template#84](https://github.com/latextemplates/scientific-thesis-template/issues/84)
- README: FAQ on a precompiled preamble with pdfLaTeX (`mylatex`) and its caveats, with a link to the decision record on compilation speed; `*.fmt` is ignored by git.
- The main file header and the PDF properties (custom entry `Template`) name the template and the generator version the document is based on. [scientific-thesis-template#93](https://github.com/latextemplates/scientific-thesis-template/issues/93)
- `Check` workflow: the weekly run compares the built PDF with the published one and uploads the highlighted differences as artifact `pdf-diff`, so a changed output after a TeX Live update is visible without an error.
- README: FAQ on changing the citation style to APA, Chicago, IEEE, etc., with a link to rendered examples of each style. [scientific-thesis-template#151](https://github.com/latextemplates/scientific-thesis-template/issues/151)

### Changed

- Writing hints that are question lists or short notes (the self-check questions on the scientific argument, the notes on the evaluation setup) are set as `mindflow` notes, gray and separated from the text, so they are visible as hints and not as thesis text.
- The longtable example uses booktabs rules (`\toprule`, `\midrule`, `\bottomrule`) without vertical lines, like the other table examples.
- README FAQ "How do I find the cause of a LaTeX error?": `-halt-on-error`, how to read the `!` line, `make log` and `texfot`, and what to look for when there is no PDF although the log shows only warnings (missing font or encoding file). [scientific-thesis-template#134](https://github.com/latextemplates/scientific-thesis-template/issues/134)

### Fixed

- Warnings in the log of a clean build are gone: "Command `\@parboxrestore` has changed", "Token not allowed in a PDF string" (the todo on abbreviations), `ifplatform` under pdfLaTeX, and the undefined italic shape of Inconsolata under LuaLaTeX; the diagonal-cell table uses `\centering`. [scientific-thesis-template#135](https://github.com/latextemplates/scientific-thesis-template/issues/135)
- LuaLaTeX: math and siunitx numbers are set in XCharter Math, the math font matching the text font; before, they were Latin Modern Math and differed in design and weight from numbers in the text. [scientific-thesis-template#36](https://github.com/latextemplates/scientific-thesis-template/issues/36)
- `rotating` is loaded before `tablefootnote`, so packages added later that need it (`ctable`, `sidewaystable`) no longer fail with "Package rotating loaded after tablefootnote". [scientific-thesis-template#101](https://github.com/latextemplates/scientific-thesis-template/issues/101)
- The abbreviations example names the right file (`abbreviations.tex`) and command (`\newabbreviation`) and explains that `\glsunset`/`\glsreset` act on the next `\gls`; README FAQ on it. [scientific-thesis-template#121](https://github.com/latextemplates/scientific-thesis-template/issues/121)


## [2026-11-01]

### Added

- Each chapter compiles on its own: `latexmk "10 - introduction"` in `chapters-en/` (or `chapters-de/`) builds that chapter with the preamble of the thesis via [subfiles](https://ctan.org/pkg/subfiles); the main files include the chapters with `\subfileinclude`, and the `Check` workflow builds the first chapter on its own and uploads its PDF. [#11](https://github.com/latextemplates/uni-stuttgart-dissertation-template/issues/11)
- Document version from git in the page header via [gitver](https://ctan.org/pkg/gitver) (commit and build time); the template is now compiled with `--shell-escape`. [#1](https://github.com/latextemplates/uni-stuttgart-dissertation-template/issues/1)
- README: FAQ on an English thesis with the German title page and Kurzfassung (use `thesis-example-en.tex`, or `\selectlanguage{english}` before `\tableofcontents` in `thesis-example.tex`). [#20](https://github.com/latextemplates/uni-stuttgart-dissertation-template/issues/20)

### Fixed

- `thesis-example.tex` (German) passes `ngerman` instead of `english` to the document class, so packages that read the class options (e.g., selnolig) treat the thesis as German.
- The chapter number box is as wide as the text, so chapter pages no longer produce an "Overfull \hbox" warning. [#21](https://github.com/latextemplates/uni-stuttgart-dissertation-template/issues/21)
- The footer no longer shows "Inhaltsverzeichnis" or the previous chapter's last section on pages where no section of the current chapter has started yet. [#16](https://github.com/latextemplates/uni-stuttgart-dissertation-template/issues/16)

## [2026-10-30]

### Added

- The citation example cites a master's and a doctoral thesis and explains the entry types for theses (`@MastersThesis`, `@Thesis` with `type`). [scientific-thesis-template#33](https://github.com/latextemplates/scientific-thesis-template/issues/33)
- Tables: `\tablefootnote` sets a footnote inside a floating table, where a plain `\footnote` is lost. [scientific-thesis-template#91](https://github.com/latextemplates/scientific-thesis-template/issues/91)
- README: FAQ on section headings sticking out into the left margin. [scientific-thesis-template#91](https://github.com/latextemplates/scientific-thesis-template/issues/91)
- Smaller PDFs: when compiling with `--shell-escape`, [graphicscache](https://ctan.org/pkg/graphicscache) re-encodes every included image once (lossless, at most 300 dpi) and caches it in `graphicscache/`; without shell escape nothing changes.
- Edits and comments by several authors: `\FA{added}`, `\FA*{removed}`, `\FA[comment]` ([phfcc](https://ctan.org/pkg/phfcc)), with the initials in the margin; one command per author, `\phfDisableCommentingCommands` for the final version.
- With `--todo=todonotes`, inline TODOs are set as a titled box.
- README: an "Advanced quick start" sets up the document as a git repository with the template as remote, so template updates can be merged later; the FAQ on synchronizing updates points to it.

### Changed

- The list of abbreviations is sorted by TeX itself (`\makenoidxglossaries`); no `makeglossaries` run is needed, so the list also appears when compiling without latexmk; `.latexmkrc` no longer calls `makeglossaries-lite`.

### Fixed

- German documents: the bibliography heading reads "Literaturverzeichnis", a cited master's thesis "Masterarbeit" (biblatex's default "Magisterarbeit"), and back references "zitiert auf S."; the German biblatex settings were never included. [scientific-thesis-template#57](https://github.com/latextemplates/scientific-thesis-template/issues/57)
- `\textcomment`: the highlighted text breaks across lines with LuaLaTeX; before, a longer passage ran into the margin.
- Table captions: the space is now between caption and table, not above the caption (KOMA-Script option `captions=tableheading`).
- Abbreviations example: the first use of `\glspl{rdbms}` reads "Relational Database Management Systems (RDBMS)" instead of "RDBMS (RDBMS)".

## [2026-10-26]

### Added

- LuaLaTeX: [linebreaker](https://ctan.org/pkg/linebreaker) sets a paragraph again with more tolerance when a line would run into the margin.
- README: "Further information" links common questions of LaTeX beginners (often referenced questions on TeX.SE, Barbara Beeton's "What every LaTeX newbie should know").
- Progress bars below headings show how far each chapter is written: `\progress{60}` below a heading draws a bar filled to 60 %; `\showprogressfalse` hides all bars for the submitted version.
- [fewerfloatpages](https://ctan.org/pkg/fewerfloatpages) avoids pages that contain only a few floats.
- `.devcontainer/devcontainer.json`: open the repository in VS Code ("Reopen in Container") or in GitHub Codespaces to work inside the TeX Live image, without a local LaTeX installation.

### Changed

- LuaLaTeX: widows and orphans are removed by [lua-widow-control](https://ctan.org/pkg/lua-widow-control), which keeps pages full by lengthening or shortening a paragraph by one line; pdfLaTeX keeps [nowidow](https://ctan.org/pkg/nowidow).
- Long URLs may break after any character ([xurl](https://ctan.org/pkg/xurl)), so they no longer run into the margin.
- `docs/latex-setup.md` no longer mentions Ubuntu 16.04.
- The README and `docs/latex-setup.md` recommend the [JabRef beta version](https://github.com/JabRef/jabref/releases), because the stable version 5.15 is too old.

### Removed

- The switched-off [spelling](https://ctan.org/pkg/spelling) package is no longer loaded.

### Fixed

- latexmk no longer reruns LaTeX just because the recorder file (`.fls`) changed, which could end in exit code 12 without any error in the log (seen with LuaLaTeX in a fresh Docker container): `.latexmkrc` ignores the `.fls`, which currfile reads for the example listings.

## [2026-10-19]

### Added

- A chapter written in plain Markdown (`chapters-<lang>/NN - markdown.md`; LuaLaTeX).
- Optional `[PDF]` link to the cited paper from JabRef's `file` field.
- Section "Threats to Validity" in the evaluation chapter of the writing hints.
- Numbered research questions (`\defRQ`, referenced as "RQ1" by `\refRQ`) using [refenums](https://github.com/koppor/refenums) (`refenums.sty`).
- VS Code: [markdownlint](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint) recommended, configured by `.markdownlint.yml`.
- VS Code: LTeX+ knows the words of the aspell word lists (`.vscode/ltex.dictionary.<language>.txt`).
- `make dictionaries` merges the word lists of aspell, LTeX+, and TeXtidote.
- CI: after a push that changes a word list, the workflow `Dictionaries` runs `make dictionaries` and commits the merged word lists.
- CI: [typos](https://github.com/crate-ci/typos) checks the spelling, also in comments (configured in `.typos.toml`).

### Changed

- Each chapter is a file in `chapters-en/` or `chapters-de/` (`NN - <name>.tex`, numbered in steps of 10), included by the main file.
- A short README.md in `chapters-en/` and `chapters-de/`.
- The parts of the writing hints (background, problem exposition, …, evaluation) are chapters.
- The caption of the cross-reference example table is above the table.
- Lines in minted listings are labeled with `\label` and referenced with `\zcref` like everything else (`\labelline` and `\refline` removed).
- Markdown example: "a whole chapter" instead of "a longer part".
- CI: aspell, textlint, and TeXtidote also check the Markdown chapter.
- CI and `make spellcheck`: aspell and TeXtidote run in the [Docker image by DANTE e.V.](https://hub.docker.com/r/danteev/texlive).
- README.md: FAQ on adding words (e.g., names of tools) to the spell checkers.
- README.md: how to run the `make` targets in Docker without a local `make`.
- README.md: link to the LaTeX snippets moved to the introduction.
- README.md: "Disabled features" is a subsection of "Benefits".
- README.md and `docs/latex-setup.md`: markdownlint findings fixed.

### Removed

- `stfloats.sty`: MiKTeX ships the package `sttools` again ([miktex-packaging#492](https://github.com/MiKTeX/miktex-packaging/issues/492)).
- `.project`: project file of the Eclipse plugin TeXlipse.

### Fixed

- Typos fixed, mostly in comments; German comments in the English files translated.
- English: algorithms are captioned "Algorithm" (instead of "Algorithmus").

## [2026-10-16]

### Added

- The LaTeX hints show UML diagrams without further tools: [MetaUML](https://ctan.org/pkg/metauml) class and component diagrams (LuaLaTeX) and a [pgf-umlsd](https://ctan.org/pkg/pgf-umlsd) sequence diagram.
- README.md: how to generate an own copy with PlantUML or Mermaid.
- [TeXtidote](https://github.com/sylvainhalle/textidote) checks spelling, grammar, and style (configuration `.textidote`, `make spellcheck-textidote`); CI checks English documents only.
- VS Code: [JabRef 4 VSCode](https://marketplace.visualstudio.com/items?itemName=jabref.jabref-4-vscode) recommended.

### Changed

- `thesis-example*.tex` use minted; the variants using the listings package are `thesis-example-basic-listings*.tex`.
- README.md: minted FAQs merged and moved up.
- docs/thesis-checklist.md: spell-checking tools named.
- `make spellcheck` runs all spell checkers (`make aspell` is now `make spellcheck-aspell`).
- GitHub workflows: actions pinned to commit SHAs.

### Fixed

- Example texts: spelling and grammar fixed.
- `make spellcheck-aspell` uses the German word list.
- Makefile: `.PHONY` lists all targets; `make spellcheck-aspell` and `make showundef` work.

## [2026-10-15]

### Added

- The LaTeX hints show how to color table rows and cells (`\rowcolor`, `\cellcolor`). [scientific-thesis-template#87](https://github.com/latextemplates/scientific-thesis-template/pull/87)
- `make log` shows the relevant messages of the LaTeX log (texlogsieve).

### Changed

- `make format` (and thus CI) indents all main files (`thesis-example*.tex`), not only `MASTER_TEX`.
- VS Code: the recommended extension is `james-yu.latex-workshop` (`manhen.latex-workshop-2` was removed from the stores).
- VS Code: the background of the PDF viewer follows the light or dark theme.
- Dependabot groups all GitHub Actions updates into one weekly PR.
- `check.yml` pins all GitHub Actions to commit SHAs.
- README.md: sections reordered.
- README.md: on Overleaf, select TeX Live 2026.
- README.md: passages in another language are an FAQ.
- README.md: links the decision records of the template generator.
- README.md: "Usage with docker" merged into "Docker-based (recommended)".
- Embedding the `.bib` file into the PDF is opt-in.
- `.latexmkrc` replaces `_latexmkrc`; it works on Overleaf, too.
- `make` runs the LaTeX tools in the Docker image (`make LOCAL=1` runs them locally).
- `vscode.settings.json` contains the Docker settings of LaTeX Workshop and does not build on save.
- README.md: compilation hints consolidated in "LaTeX compilation".
- minted compiles without `--shell-escape`.

### Fixed

- The README links the `figures/` directory, and `.dockerignore` excludes the generated `figures/*.pdf_tex` files. [generator-latex-template#586](https://github.com/latextemplates/generator-latex-template/pull/586)
- The list of abbreviations is generated when building with `latexmk`.
- The `.markdown.in` file of the markdown package is ignored by git and removed by `latexmk -c`.
- textlint ignores expl3 function names, Markdown reference IDs, and the name of the markdown package.
- German documents load only `autotype` (not additionally `selnolig`) for correct ligatures.
- `make view` opens the PDF on Linux and macOS.
- German documents configure `autotype` with `ligatures=selective` instead of the outdated `ligbreak`.
- `vscode.settings.json`: the recipes run `lualatex` (resp. `pdflatex`) with the right bibliography tool.

## [2026-10-14]

### Added

- The LaTeX hints show how to write text in Markdown using the [markdown](https://ctan.org/pkg/markdown) package - easing the start for LaTeX newcomers. The example is shown when compiling with LuaLaTeX; with pdfLaTeX, a hint is shown instead. The package's cache directory (`_markdown_*/`) is ignored by git. Markdown references such as `<#tbl:markdown>` typeset the type name and the number ("Table 1").
- The header of the main file states in which lines `\begin{document}` and the first heading are, so the content is found without scrolling through the long preamble.

### Changed

- The README uses the TeX Live image of the Island of TeX directly (also in the VS Code setting `latex-workshop.docker.image.latex`) - building an own image `ltg` is no longer needed. The commands to compile in the container are copy-and-paste ready for Windows (PowerShell and Command Prompt), Linux, and macOS.
- `docs/latex-setup.md` gives copy-and-paste ready docker commands for Windows (PowerShell and Command Prompt), Linux, and macOS.
- The how-to text references sections via `\Zcref` instead of a hardcoded `Section~\ref`.
- The README's tool hints distinguish a Docker-based setup (recommended) from a traditional installation: the [TeX Live image by the Island of TeX](https://gitlab.com/islandoftex/images/texlive) works the same on Windows, macOS, and Linux and makes `minted` work without a separate Python setup. The "Usage with docker" section and the VS Code hints (LaTeX Workshop can compile in the container) are linked from there.
- `docs/latex-setup.md` is structured the same way: "Docker-based (recommended)" with the Docker installation, the command line, and the TeXstudio commands for all operating systems, and "Traditional" with the former Ubuntu and Windows hints.
- The quick start notes that the font and `latexminted` steps are not needed with the Docker-based setup.

## [2026-10-08]

### Added

- The `Check` workflow has a `textlint` job that reports weakening words (e.g., "clearly", "just") in the English `.tex` files as annotations, without failing the build ("only" is allowed). Configure it in `.textlintrc.json`; the README shows how to run it locally.
- [`docs/thesis-checklist.md`](docs/thesis-checklist.md): a checklist to work through before handing in your thesis, linked from the README and the writing hints.
- The README and the writing hints recommend the open-access book [Student Thesis Projects](https://vdf.ch/product/student-thesis-projects-en.html), and the writing hints explain how to write both for readers who read from beginning to end and for readers who open the thesis anywhere.
- The figure examples show how to include a JPEG photo (`figures/ulm-minster.jpg`, CC0 from Wikimedia Commons).
- The listings example shows a listing spanning multiple pages: use a non-floating listing for long code, because floating listings cannot break across pages.

### Changed

- Cross-references use [zref-clever](https://ctan.org/pkg/zref-clever) instead of [cleveref](https://ctan.org/pkg/cleveref), because zref-clever works with tagged (accessible) PDFs: write `\zcref{...}` instead of `\cref` and, at the start of a sentence, `\Zcref{...}` (short for `\zcref[S]{...}`) instead of `\Cref`. Page-aware references use `\zvref` ([zref-vario](https://ctan.org/pkg/zref-vario)) instead of `\vref`.
- `_latexmkrc` is organized in sections and lists commented-out alternatives for continuous preview (`-pvc`), the job name, and the PDF viewer (e.g., evince).
- The example texts and the writing hints (abstract guide, chapter-structure hints) avoid words that textlint's `write-good` rule flags (`rarely`, `a few`, `several`, `usually`, `various`, `likely`), so a fresh thesis has no textlint annotations. A sentence-initial `Finally,` is allowed in `.textlintrc.json`, because it marks a sequence rather than weakening a statement.
- The paragraph example links Andrew Stacey's *Document Revision System* by title with the URL in a footnote, and the hyphenation example shows the short `\verb` snippets `\allowbreak{}` and `"=` instead of whole words, so that neither runs out of a narrow column.

### Fixed

- Long code lines without spaces (e.g., `\includegraphics[width=.4\linewidth]{example-image-a}`) in the "Corresponding LaTeX code" boxes of the `listings` variant are wrapped instead of running out of the box.
- Fixed typos in the example and writing-hint texts.
- `latexmk -pv` opens the PDF on Linux and macOS: the SumatraPDF viewer is only configured on Windows.

## [2026-07-30]

### Added

- The README now links the [latex-snippets site](https://latextemplates.github.io/latex-snippets/) near the top, so you can inspect the source snippets this template is assembled from.
- Soft-wrapped lines in code listings now show a gray hook arrow (↪) at the start of each continuation line, so they are distinguishable from real line breaks; the arrow is not copied when you select the code from the PDF.
- The compiled PDF now embeds `bibliography.bib`, so the reference data can be extracted from the PDF (e.g., with JabRef).

## [2026-06-30]

### Added

- Inline acronym typesetting with `\initialism` (and the ready-made `\OMG`, `\BPEL`, `\BPMN`, `\UML`) — a lightweight alternative to the glossary (`\gls`) for acronyms you do not want in the list of abbreviations. It now works (the required `lccaps` package is loaded) and is demonstrated by a new example in the "LaTeX Hints" chapter.

### Fixed

- The generated German aspell dictionary (`.aspell.de.pws`) is now tagged as language `de` (was `en`), fixing the CI spell-check for the German thesis.

## [2026-06-25]

### Added

- New example sections in the "LaTeX Hints" chapter: Formulas and Equations, Figures with TikZ, Plots with pgfplots, tables spanning multiple pages (`longtable`), and an optional UML diagram example (`tikz-uml` or PlantUML).
- Instructions for using VS Code with the LaTeX Workshop extension.

### Changed

- Typesetting improvements: widow/orphan control, top-aligned floats on float-only pages, and more table row spacing.

## [2025-04-11]

### Added

- Added support to use `lualatex-dev`.
- Added more words to personal aspell dictionary.
- Added `.aspell.de.pws` for German documents.
- Added support for TeXLive 2025.

### Fixed

- Fixed utf-8 marking in generated `.aspell-en.pws`.

## Removed

- Removed support for TeXLive 2023.

## [2025-03-04]

### Changed

- Updated [zauguin/install-texlive](https://github.com/zauguin/install-texlive) to `v4`.

## [2025-02-12]

### Fixed

- `pdflatex` run works again if both lualatex and pdflatex are used.

## [2025-01-31]

### Added

- `commands.tex` now collects all LaTeX macros / commands for a better overview on available (custom) LaTeX commands.

### Changed

- Changed names of example files (no `-listings` part for English template).

### Fixed

- Fixed magic comment `!BIB program` for biblatex.
- Database mode for JabRef is now biblatex.
- Fixed path to `cover.tex` in `README.md`.

## [2025-01-25]

### Added

- Added [TeXcount](https://app.uio.no/ifi/texcount/index.html) to GitHub workflow summary.
- GitHub workflow job summary for `latexmk` generated using [texlogsieve](https://ctan.org/pkg/texlogsieve).

### Fixed

- Fixed links to example PDFs. [#23](https://github.com/latextemplates/uni-stuttgart-dissertation-template/issues/23)
- Fixed indent issues in German example document.

## [2025-01-23]

### Changed

- Major restructuring to support the [LaTeX Template Generator](https://github.com/latextemplates/generator-latex-template).
- Moved contents of `shared/template.tex` into `thesis-example.tex` for having a single `.tex` file.

### Fixed

- Year on the title page is derived from `\date{\today}`.

## 2022-06-04

### Added

- Example PDFs are generated using GitHub actions and published on GitHub pages
- `CHANGELOG.md`

### Changed

- Footnotes are now continuous throughout the document. [#24](https://github.com/latextemplates/uni-stuttgart-dissertation-template/issues/24)

### Fixed

- `Dockerfile` is now for TeXLive 2022

[Unreleased]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2026-12-03...HEAD
[2026-12-03]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2026-11-20...2026-12-03
[2026-11-20]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2026-11-04...2026-11-20
[2026-11-04]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2026-11-03...2026-11-04
[2026-11-03]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2026-11-01...2026-11-03
[2026-11-01]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2026-10-30...2026-11-01
[2026-10-30]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2026-10-26...2026-10-30
[2026-10-26]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2026-10-19...2026-10-26
[2026-10-19]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2026-10-16...2026-10-19
[2026-10-16]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2026-10-15...2026-10-16
[2026-10-15]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2026-10-14...2026-10-15
[2026-10-14]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2026-10-08...2026-10-14
[2026-10-08]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2026-07-30...2026-10-08
[2026-07-30]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2026-06-30...2026-07-30
[2026-06-30]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2026-06-25...2026-06-30
[2026-06-25]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2025-04-11...2026-06-25
[2025-04-11]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2025-03-04...2025-04-11
[2025-03-04]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2025-02-12...2025-03-04
[2025-02-12]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2025-01-31...2025-02-12
[2025-01-31]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2025-01-25...2025-01-31
[2025-01-25]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2025-01-23...2025-01-25
[2025-01-23]: https://github.com/latextemplates/uni-stuttgart-dissertation-template/compare/2022-06-04...2025-01-23

<!-- markdownlint-disable-file MD013 MD024 CHANGELOG-RULE-003 -->
