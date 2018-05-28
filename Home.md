Welcome to the Document-design wiki!


# General typesetting
A whole page is dedicated to [typesetting mathematics](https://github.com/texstremists/Document-design/wiki/Typesetting-math).

## Typesetting scientific quantities
This applies to units, numbers and such. The main rules are summarised in the [NIST rules and style conventions](https://physics.nist.gov/cuu/Units/checklist.html).

The LaTeX reference for such typesetting is the [siunitx](https://ctan.org/pkg/siunitx) package. Its manual is worth reading, and even someone not using LaTeX will find there important guidelines for correct typesetting. Below are listed its main features.
- `\SI` macro for quantity+unit. E.g. `\SI{54.57}{\kilo\joule\per\cubic\metre}`. See also `\SIlist` and `\SIrange`.
- `\si` macro for unit alone. E.g. `values are in \si{\kilo\joule\per\cubic\metre}`.
- `\num` macro for quantities alone. E.g. `\num{8.47e-1+-.1}`. See also `\numlist` and `\numrange`.
- `S` column type for proper alignment in tabular with different number of figures. E.g. to align in a same column 9.686, -102.1 and 23x10^-4.
Its manual is well-designed for impatient readers, and rife with examples.

## Accessing text width in LaTeX
Lengths related to page layout can be accessed through macros, e.g. `\paperheight`; see the [wikibook](https://en.wikibooks.org/wiki/LaTeX/Page_Layout) for a list. Text width is a complex one because columns, lists, etc. may change it throughout a document. Here is a summary of the most useful lengths:
- `\paperwidth`: page width, invariable;
- `\textwidth`: total width of the text area (i.e. page width minus the side margins);
- `\columnwidth`: width of the current column;
- `\linewidth`: width of the current line.
The latter one is the most variable and thus is what should generally be used to access local text width (e.g. for float size).

Most of this section is adapted from [this answer](https://tex.stackexchange.com/a/17085) on tex.stackexchange. [This other one](https://tex.stackexchange.com/a/16956) provides a more detailed explanation (e.g. `minipage` influence).

## Abbreviation spacing issue
This is about spacing issues; for general typesetting of abbreviations, see the [acronym](https://ctan.org/pkg/acronym) package.

[Work in progress]

[//]: # (https://english.stackexchange.com/a/8383)
[//]: # (http://grammar.ccc.commnet.edu/grammar/abbreviations.htm)


# Presentation slides

[beamer-clock](https://github.com/texstremists/Document-design/blob/master/Beamer/beamer-clock/beamerClock.md): a command for a clock-like display of frame numbers in beamer.

## Beamer: `fragile` frame option
If one tries to use verbatim text inside a **frame** environment, cryptic error messages are the result. Providing the `fragile` option to the environment solves this issue.
This blog post explains why: http://pbelmans.ncag.info/blog/2011/02/20/why-latex-beamer-needs-fragile-when-using-verbatim/


## Dark beamer themes:
- [solarized](https://github.com/texstremists/Document-design/blob/master/Beamer/beamercolorthemesolarizeddark.sty)
- [zenburn](https://github.com/texstremists/Document-design/blob/master/Beamer/beamercolorthemezenburn.sty)

# Typefaces

- [fontastic](https://github.com/texstremists/Document-design/blob/master/typefaces/fontastic.tex): a file to compare many different typefaces available to LaTeX. It is unlikely that you can compile it as it is since many of these are not included in a standard LaTeX distribution; therefore, the PDF output is provided as well.
- [sans-serif-math](https://github.com/texstremists/Document-design/blob/master/typefaces/sans-serif-math.tex): A file to show different sans serif math fonts available to LaTeX. It is purportedly comprehensive, yet you are welcome to add any missing font. Its PDF outputs for every font have been concatenated into [sans-serif-math_showcase](https://github.com/texstremists/Document-design/blob/master/typefaces/sans-serif-math_showcase.pdf) for comparison purposes. 

# Templates

[label-print](https://github.com/texstremists/Document-design/tree/master/Latex/labelPrint): a LaTeX template for printing neat labels with custom size.


# Submitting with biblatex
With (natbib+)bibtex, the content of the .bbl file can be copied into the .tex before submission. This prevent any mishap with bibliography compilation.
This is all the more relevant with biblatex+biber, since it is rarely supported by journals.
To do the same with this combination, use the following code ([source](https://tex.stackexchange.com/questions/12175/biblatex-submitting-to-a-journal)).

```
\documentclass{...}
...
\usepackage[style=numeric-verb]{biblatex}% change it for your needs 
\addbibressource{examples}
%-------------- start insert modified commands ------------------
\makeatletter
\def\blx@bblfile@biber{%
  \blx@secinit
  \begingroup
  \blx@bblstart
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%
%% copy here the contents of the created bbl file
%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  \blx@bblend
  \endgroup
  \csnumgdef{blx@labelnumber@\the\c@refsection}{0}}
\makeatother
%-------------- end insert modified commands ------------------
...
\begin{document}
...
\printbibliography
\end{document}
```
