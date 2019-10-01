
**Contents**

   * [Getting help](#getting-help)
   * [General typesetting](#general-typesetting)
	  * [Unbreakable spaces](#unbreakable-spaces)
      * [Typesetting scientific quantities](#typesetting-scientific-quantities)
      * [Accessing text width in LaTeX](#accessing-text-width-in-latex)
      * [Abbreviation spacing issues](#abbreviation-spacing-issues)
         * [Some rules](#some-rules)
         * [The issues](#the-issues)
         * [Solutions](#solutions)
         * [Alternatives](#alternatives)
      * [Hyphens and dashes](#hyphens-and-dashes)
      * [Quotation marks](#quotation-marks)

# Getting help
The documentation of a package can be viewed by issuing the `texdoc <packagename>` command (distributed with both MiKTeX and TeXlive) from the terminal. The *TeXstudio* editor can also open it by ctrl-clicking on the package name.

# Unbreakable spaces

An unbreakable space is a space which cannot be replaced by a line break. The LaTeX command to insert such a space is `~`. Obviously, it is only useful when the preceding and following characters are not spaces: `answer~42` cannot be separated by a line break, whereas `answer ~ 42` can.
This [TSE answer](https://tex.stackexchange.com/a/15555) provides a good set of rules regarding systematic uses of these spaces.

# Typesetting scientific quantities
This applies to units, numbers and such. The main rules are summarised in the [NIST rules and style conventions](https://physics.nist.gov/cuu/Units/checklist.html).

The LaTeX reference for such typesetting is the [siunitx](https://ctan.org/pkg/siunitx) package. Its manual is worth reading, and even someone not using LaTeX will find there important guidelines for correct typesetting. Below are listed its main features.
- `\SI` macro for quantity+unit. E.g. `\SI{54.57}{\kilo\joule\per\cubic\metre}`. See also `\SIlist` and `\SIrange`.
- `\si` macro for unit alone. E.g. `values are in \si{\kilo\joule\per\cubic\metre}`.
- `\num` macro for quantities alone. E.g. `\num{8.47e-1+-.1}`. See also `\numlist` and `\numrange`.
- `S` column type for proper alignment in tabular with different number of figures. E.g. to align in a same column 9.686, -102.1 and 23x10^-4.
  Its manual is well-designed for impatient readers, and rife with examples. If you wonder 'Why use a package to typeset units?', then you should read the answers to [that question](https://tex.stackexchange.com/questions/107818/why-use-a-package-to-typeset-units) on tex.stackexchange.

# Accessing text width in LaTeX
Lengths related to page layout can be accessed through macros, e.g. `\paperheight`; see the [wikibook](https://en.wikibooks.org/wiki/LaTeX/Page_Layout) for a list. Text width is a complex one because columns, lists, etc. may change it throughout a document. Here is a summary of the most useful lengths:
- `\paperwidth`: page width, invariable;
- `\textwidth`: total width of the text area (i.e. page width minus the side margins);
- `\columnwidth`: width of the current column;
- `\linewidth`: width of the current line.

The latter one is the most variable and thus is what should generally be used to access local text width (e.g. for float size).

Most of this section is adapted from [this answer](https://tex.stackexchange.com/a/17085) on tex.stackexchange. [This other one](https://tex.stackexchange.com/a/16956) provides a more detailed explanation (e.g. `minipage` influence).

# Abbreviation spacing issues
_This is about spacing issues; for general typesetting of abbreviations, see the [acronym](https://ctan.org/pkg/acronym) package._

If the following explanation looks too daunting to you, jump to the example file linked at the end.

## Some rules

We discuss here only abbreviations that end with a period (e.g. i.e., ibid., Ph.D.). First, let us recall the simple rules that applies to one such abbreviation:
1. if it ends the sentence, it must be followed by an inter-sentence space;
2. if it does not end the sentence, it must be followed either by an inter-word space or a punctuation;
3. there must *not* be two consecutive periods (e.g. no "[...] etc.. New sentence").

For references and further details, see [this answer](https://english.stackexchange.com/a/8383) on tex.stackexchange which refers to [Grammar.ccc.com](http://grammar.ccc.commnet.edu/grammar/abbreviations.htm) and [this other one](https://tex.stackexchange.com/a/25893) which quotes _The Chicago Manual of Style_ and Robert Bringhurst's _The Elements of Typographic Style_.

N.b. This section deals with English typography; in French typography, there is no difference between inter-word space and inter-sentence space (see example file linked below).

## The issues

The distinction between a period that ends a sentence and one that does not is complex, as far as computers understand it. Document composition system follow some rules of thumb of various refinement to handle the most common occurrences, but none get it right every time. Consequently, users must be aware of those limitations and fix their system's mistakes. Henceforth, we will focus on LaTeX.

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

## Solutions

The violation of rule 1, in case 1, is the most straightforward to handle: the macro `\@.` inserts a period which will be processed as an end-of-sentence period. E.g. write
```latex
I have never been to the USA\@. This is too expensive a trip.
```
This solution is explained in detail in [this answer](https://tex.stackexchange.com/a/55112). No automation is possible since there is no simple, reliable way to programmatically decide whether such period ends a sentence.

The violation of rule 2, in case 2, also has a straightforward solution, but there are possibilites for automated fixes as well (because the number of abbreviations is limited). The straightforward, manual solution is the macro `\␣` (backslash followed by a space), which inserts an inter-word space. E.g. write
```latex
As a consequence of case 2, e.g.\ the sentence [...] rule 2.
```
See [this answer](https://tex.stackexchange.com/a/2236) for reference. The surrounding discussion provide insights into other solutions, which are detailed below.

What follows discusses options for a systematic fix of the latter issue, i.e. a macro to be used in lieu of the abbreviation, with automatic clever spacing (e.g. `[...] case 2, \myeg{} the sentence [...]`). Here are the requirements to meet:
1. if the macro is followed by a space, it must be set as an inter-word space;
2. if the macro is followed by a punctuation, no space must be inserted;
3. if the macro is followed by a period, rule 3 must be enforced.

The key macro here is `\@`: it inserts an inter-word space _unless followed by a punctuation_. See [this answer](https://tex.stackexchange.com/a/116530/162795) for a lengthier explanation. Therefore, the macro
```latex
\newcommand{\myeg}{e.g.\@}
```
meets requirements 1 and 2.

To meet requirement 3, the macro `\ifnextchar{}{}{}` is sufficient for a semi-automated solution. This macro is explained in depth in [this answer](https://tex.stackexchange.com/a/57790/162795). Its arguments follow the structure if-then-else. Define
```latex
\newcommand{\myeg}{e.g\ifnextchar{.}{}{.\@}}
\newcommand{\myEg}{E.g\ifnextchar{.}{}{.\@}}
```
To understand why this is only semi-automated, consider the following example
```latex
Since the latin abbreviation \myeg{} stands for ``for example'', you may begin or end a sentence with it. \myEg{}, I began this sentence with \myeg. This is a new sentence.
```
If the first  macro had been typed as `\myeg` (without `{}`), the following space would have been gobbled by the macro (notwithstanding our `\@`), thus yielding "[...] abbreviation e.g.stands [...]". Conversely, if the third macro had been typed as `\myeg{}`, then the next character would have been the empty group `{}` and not `.`, hence the result "[...] with e.g.. This [...]". Therefore, this semi-automated solution require the user to remove the empty group `{}` when closing a sentence.
I deliberately added a comma after the second occurrence to show that this situation is correctly typeset. One may surmise that working around this spacing issue is one possible reason for the popularity of this following comma in the USA.

Finally, a fully automated---if less robust---solution additionally uses the clever `\xspace` macro from its [eponym package](http://www.ctan.org/pkg/xspace). This macro purportedly prevents a macro from gobbling the following space, i.e. insert a "smart" space, thus removing the need to append an empty group `{}`. Therefore, the following definition
```latex
\newcommand{\myeg}{e.g\ifnextchar{.}{}{.\@}\xspace}
\newcommand{\myEg}{E.g\ifnextchar{.}{}{.\@}\xspace}
```
would allow the homogeneous syntax
```latex
Since the latin abbreviation \myeg stands for ``for example'', you may begin or end a sentence with it. \myEg, I began this sentence with \myeg. This is a new sentence.
```
Credit goes to [this answer](https://tex.stackexchange.com/a/15017). This solution is deemed less robust because `\xspace` addresses a difficult issue and has been known to be wrong. For an explanation from its author, see [this answer](https://tex.stackexchange.com/a/86620).

N.b. As illustrated above, you need a different macro for each possible capitalisation of an abbreviation (e.g. \myIe, \myNb, \myPS, etc.).

All of this is illustrated in this [minimal example](https://github.com/texstremists/Document-design/blob/master/unsorted/abbreviation-spacing.tex), commented and easy to compile.

## Alternatives

[This answer](https://tex.stackexchange.com/a/62608/162795) mentions two other packages whose purpose is apparently to solve this issue: [xpunctuate](http://ctan.org/pkg/xpunctuate) and [foreign](http://ctan.org/pkg/foreign). Any feedback on them would be appreciated here.


# Hyphens and dashes

Put aside bars and swung dash, the hyphen (`-`), en-dash  (`--`) and em-dash  (`---`) should be differentiated and used with care.
Based on a cultural magazine and on a forum discussion among some native speakers (links below), the following is recommended:
- do not use dashes too often as it disrupts the flow of a sentence
- the en-dash is used for ranges
- use either an em-dash or a [space] en-dash [space]. The latter one is more common in German and French, while the former one in American English
- do not use two em-dashes in the middle of a sentence to insert additional information
- do not use asymmetric spacing around a dash
- em-dashes are often used as a pause or a pseudo-comma

Sources:
- the recommendations above are from [this website](https://themillions.com/2018/01/regarding-the-em-dash.html) and from [this forum discussion](https://news.ycombinator.com/item?id=16088794)
- shallow but efficient: [wikipedia summary](https://en.wikipedia.org/wiki/Wikipedia:Hyphens_and_dashes) and [stackexchange answer](https://english.stackexchange.com/a/2126) to the general question of use
- specific case of linking names (e.g. Portevin--Le Châtelier \*wink\*) and compound words: [stackexchange thread](https://tex.stackexchange.com/questions/46216/correct-use-of-hyphen-en-dash-or-em-dash-in-compound-words)
- exhaustive: [wikipedia page](https://en.wikipedia.org/wiki/Dash#Em_dash) and the excellent [Punctuation Guide](http://www.thepunctuationguide.com/hyphen-and-dashes.html).


# Quotation marks

Quotation marks are used in several [different situations](http://www.thepunctuationguide.com/quotation-marks.html). The American English double quotation marks are typeset in LaTeX with the pair \``   ''\. For other languages, see the [Wikipedia 
article](https://en.wikipedia.org/wiki/Quotation_mark?oldformat=true#Summary_table)).

For a uniform typesetting, consistent with your chosen language and supporting nested quotes, we recommend to use the `\enquote` macro instead: `\enquote{some quoted text}`. It is provided by the `csquotes` package, featured in our list of [no-brainer packages](https://github.com/texstremists/Document-design/wiki/Good-practices#no-brainer-packages). Furthermore, some bibliography packages (`biblatex` at least) use it to typeset consistently your bibliography.

*TODO: write about block quotes in LaTeX*
