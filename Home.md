[//]: # "This is how you write a comment"
[//]: # "source: https://stackoverflow.com/a/20885980"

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

## Abbreviation spacing issues
_This is about spacing issues; for general typesetting of abbreviations, see the [acronym](https://ctan.org/pkg/acronym) package._

If the following explanation looks too daunting to you, jump to the example file linked at the end.

### Some rules

We discuss here only abbreviations that end with a period (e.g. i.e., ibid., Ph.D.). First, let us recall the simple rules that applies to one such abbreviation:
1. if it ends the sentence, it must be followed by an inter-sentence space;
2. if it does not end the sentence, it must be followed either by an inter-word space or a punctuation;
3. there must *not* be two consecutive periods (e.g. no "[...] etc.. New sentence").

For references and further details, see [this answer](https://english.stackexchange.com/a/8383) on tex.stackexchange which refers to [Grammar.ccc.com](http://grammar.ccc.commnet.edu/grammar/abbreviations.htm) and [this other one](https://tex.stackexchange.com/a/25893) which quotes _The Chicago Manual of Style_ and Robert Bringhurst's _The Elements of Typographic Style_.

N.b. This section deals with English typography; in French typography, there is no difference between inter-word space and inter-sentence space (see example file linked below).

### The issues

The distinction between a period that ends a sentence and one that does not is complex, as far as computers understand it. Document composition system follow some rules of thumb of various refinement to handle the most common occurrences, bot none get it right every time. Consequently, users must be aware of those limitations and fix their system's mistakes. Henceforth, we will focus on LaTeX. 

Whenever LaTeX encounters the combination letter+period+space' (e.g. 'D. '), it proceeds as follows 
1. if the letter is uppercase, the space is set as an inter-word space;
2. if the letter is lowercase, the space is set as an inter-sentence space.

As a consequence of case 1, e.g.
- the sentence "My Ph.D. will kill me"(*) will have correct spacing, whereas
- the sentence "I have never been to the USA. This is too expensive a trip." will not abide by rule 1.

(*)Note that, if you follow Bringhurst's recommendation (from the previous link) you will want to add a thin space after 'Ph.'. 

As a consequence of case 2, e.g.
- the sentence "We have whisky, rhum, vodka, etc. What will you have?" will have correct spacing, whereas
- the sentence "As a consequence of case 2, e.g. the sentence [...] rule 2." will not abide by rule 2.

Reference: [this answer](https://tex.stackexchange.com/a/55112) on tex.stackexchange.

### Solutions

The violation of rule 1, in case 1, is the most straightforward to handle: the macro `\@.` inserts a period which will be processed as an end-of-sentence period. E.g. write
```
I have never been to the USA\@. This is too expensive a trip.
```
This solution is explained in detail in [this answer](https://tex.stackexchange.com/a/55112). No automation is possible since there is no simple, reliable way to programmatically decide whether such period ends a sentence.

The violation of rule 2, in case 2, also has a straightforward solution, but there are possibilites for automated fixes as well (because the number of abbreviations is limited). The straightforward, manual solution is the macro `\␣` (backslash followed by a space), which inserts an inter-word space. E.g. write
```
As a consequence of case 2, e.g.\ the sentence [...] rule 2.
```
See [this answer](https://tex.stackexchange.com/a/2236) for reference. The surrounding discussion provide insights into other solutions, which are detailed below.

What follows discusses options for a systematic fix of the latter issue, i.e. a macro to be used in lieu of the abbreviation, with automatic clever spacing (e.g. `[...] case 2, \myeg{} the sentence [...]`). Here are the requirements to meet:
1. if the macro is followed by a space, it must be set as an inter-word space;
2. if the macro is followed by a punctuation, no space must be inserted;
3. if the macro is followed by a period, rule 3 must be enforced.

The key macro here is `\@`: it inserts an inter-word space _unless followed by a punctuation_. See [this answer](https://tex.stackexchange.com/a/116530/162795) for a lengthier explanation. Therefore, the macro
```
\newcommand{\myeg}{e.g.\@}
```
meets requirements 1 and 2.

To meet requirement 3, the macro `\ifnextchar{}{}{}` is sufficient for a semi-automated solution. This macro is explained in depth in [this answer](https://tex.stackexchange.com/a/57790/162795). Its arguments follow the structure if-then-else. Define
```
\newcommand{\myeg}{e.g\ifnextchar{.}{}{.\@}}
\newcommand{\myEg}{E.g\ifnextchar{.}{}{.\@}}
```
To understand why this is only semi-automated, consider the following example
```
Since the latin abbreviation \myeg{} stands for ``for example'', you may begin or end a sentence with it. \myEg{}, I began this sentence with \myeg. This is a new sentence.
```
If the first  macro had been typed as `\myeg` (without `{}`), the following space would have been gobbled by the macro (notwithstanding our `\@`), thus yielding "[...] abbreviation e.g.stands [...]". Conversely, if the third macro had been typed as `\myeg{}`, then the next character would have been the empty group `{}` and not `.`, hence the result "[...] with e.g.. This [...]". Therefore, this semi-automated solution require the user to remove the empty group `{}` when closing a sentence.
I deliberately added a comma after the second occurrence to show that this situation is correctly typeset. One may surmise that working around this spacing issue is one possible reason for the popularity of this following comma in the USA.

Finally, a fully automated---if less robust---solution additionally uses the clever `\xspace` macro from its [eponym package](http://www.ctan.org/pkg/xspace). This macro purportedly prevents a macro from gobbling the following space, i.e. insert a "smart" space, thus removing the need to append an empty group `{}`. Therefore, the following definition
```
\newcommand{\myeg}{e.g\ifnextchar{.}{}{.\@}\xspace}
\newcommand{\myEg}{E.g\ifnextchar{.}{}{.\@}\xspace}
```
would allow the homogeneous syntax
```
Since the latin abbreviation \myeg stands for ``for example'', you may begin or end a sentence with it. \myEg, I began this sentence with \myeg. This is a new sentence.
```
Credit goes to [this answer](https://tex.stackexchange.com/a/15017). This solution is deemed less robust because `\xspace` addresses a difficult issue and has been known to be wrong. For an explanation from its author, see [this answer](https://tex.stackexchange.com/a/86620).

N.b. As illustrated above, you need a different macro for each possible capitalisation of an abbreviation (e.g. \myIe, \myNb, \myPS, etc.).

All of this is illustrated in this [minimal example](https://github.com/texstremists/Document-design/blob/master/Latex/abbreviation-spacing.tex), commented and easy to compile.

### Alternatives

[This answer](https://tex.stackexchange.com/a/62608/162795) mentions two other packages whose purpose is apparently to solve this issue: [xpunctuate](http://ctan.org/pkg/xpunctuate) and [foreing](http://ctan.org/pkg/foreign). Any feedback on them would be appreciated here.


## Hyphens and dashes

Put aside bars and swung dash, the hyphen (`-`), en-dash  (`--`) and em-dash  (`---`) should be differentiated and used with care.

[A summary would be welcome]

Sources: 
- shallow but efficient: [wikipedia summary](https://en.wikipedia.org/wiki/Wikipedia:Hyphens_and_dashes) and [stackexchange answer](https://english.stackexchange.com/a/2126) to the general question of use 
- specific case of linking names (e.g. Portevin--Le Châtelier \*wink\*) and compound words: [stackexchange thread](https://tex.stackexchange.com/questions/46216/correct-use-of-hyphen-en-dash-or-em-dash-in-compound-words)
- exhaustive: [wikipedia page](https://en.wikipedia.org/wiki/Dash#Em_dash) and the excellent [Punctuation Guide](http://www.thepunctuationguide.com/hyphen-and-dashes.html).


# Presentation slides

[beamer-clock](https://github.com/texstremists/Document-design/blob/master/Beamer/beamer-clock/beamerClock.md): a command for a clock-like display of frame numbers in beamer.

## Beamer: `fragile` frame option
If one tries to use verbatim text inside a **frame** environment, cryptic error messages are the result. Providing the `fragile` option to the environment solves this issue.
This blog post explains why: http://pbelmans.ncag.info/blog/2011/02/20/why-latex-beamer-needs-fragile-when-using-verbatim/


## Dark beamer themes:
- [solarized](https://github.com/texstremists/Document-design/blob/master/Beamer/beamercolorthemesolarizeddark.sty)
- [zenburn](https://github.com/texstremists/Document-design/blob/master/Beamer/beamercolorthemezenburn.sty)

## Metropolis: enlarge your progression bar
The beamer theme [metropolis](https://ctan.org/pkg/beamertheme-metropolis) has a nice progression. In some situations, however, its default thickness is too thin for it to be seen. There are several progression bars, depending on the options passed to the package, and here are the related lengths
```
\metropolis@titleseparator@linewidth
\metropolis@progressonsectionpage@linewidth
\metropolis@progressinheadfoot@linewidth
```

To set one to 1pt (e.g.), use
```
\makeatletter
\setlength{\metropolis@progressinheadfoot@linewidth}{1pt}
\makeatother
```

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

N.b. While this may solve many issues, nothing can be taken for granted regarding a journal's composition system. There is no guessing what may be available and [some](https://publications.agu.org/files/2016/11/AGU-Latex-Instructions.pdf) even forbid the usage of `\newcommand`. See [this answer](https://tex.stackexchange.com/a/12179/162795) for a (seven-year old) explanation.
