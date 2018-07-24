
Here is a collection of information, mostly sources and summaries, hopefully helpful for clarifying common interrogations. Most (all) of them are **opinion-based**, therefore the suggestions below are not DOs and DON'Ts but rather *COULDs* and *SHOULDN'T*s.

**Contents**
   * [Spacing](#spacing)
      * [Typography rules](#typography-rules)
         * [No space](#no-space)
         * [Thin space](#thin-space)
         * [Thick space](#thick-space)
         * [Em quad](#em-quad)
         * [Two-em quad](#two-em-quad)
      * [Math spacing in LaTeX](#math-spacing-in-latex)
   * [Fractions](#fractions)
   * [Typeface](#typeface)
      * [Differential operator definition](#differential-operator-definition)
   * [Punctuation](#punctuation)
   * [Bold series](#bold-series)
   * [Clever equation numeration](#clever-equation-numeration)

# Spacing

## Typography rules

The following text is a citation (*i.e.* a shameless copy) of the excellent [Gonzalo Medina's answer on stackexchange](https://tex.stackexchange.com/a/25861/153854). Follow the link for LaTeX examples and discussions.

> The classic *Mathematics into Type*, by Ellen Swanson (the AMS has made a PDF copy available [`here`](ftp://ftp.ams.org/pub/author-info/documentation/howto/mit-2.pdf)), gives a good explanation (Section **3.1 SPACING BETWEEN SYMBOLS IN MATHEMATICS**) of when to use no space, thin space, thick space, em quad and two-em quad in math mode. A brief summary:
### No space
 - Between two symbols and between a number and the symbol it
   multiplies.
 -  Before and after subscripts, superscripts, parentheses, braces,
   brackets, and vertical rules.
 -  In expressions in the subscript or superscript.
### Thin space
 - Before and after symbols used as verbs.
 - Before and after symbols used as conjunctions.
 - After, but not before `+`, `-`, `\pm`, `\mp` used as an adjective.
 - After the commas in sets of symbols, sequences of fractions, and coordinates of points.
 - Before and after the symbols of integration, summation, product, and
union.
 - Before and after functions set in roman type. Exceptions: If any of these functions are preceded or followed by parentheses, braces, brackets, or bars, then the space is eliminated.
 - Before and after vertical rules appearing singly rather than in pairs; the
same rule holds for a colon that is used as a mathematical symbol rather
than as punctuation.
 - Before back subscripts.
 - Before and after `ds`, `dx`, and similar combinations of `d` and another symbol following.
### Thick space
 - Before the parenthesis in congruences in text.
 - Before a mathematical condition in text.
### Em quad
 - Between a symbolic statement and a verbal expression in displayed expressions.
 - Around conjunctions.
### Two-em quad
 - Between two separate equations or inequalities in the same line.
 - Between a symbolic statement and a condition on the statement.


## Math spacing in LaTeX

Mathematics spacing is a built-in feature of TeX, so you usually don't have to deal with thin (`\,`) or thick (`\␣`: backslash followed by a space) spaces. `\quad` and `\qquad` do have to be added manually.

The spacing of mathematical operators (`\sin`,`\cos`, *etc*.) will be automatically managed.  N.b. the set operator '\' has its own macro for proper spacing: cf. `A\backslash B` and `A\setminus B`. For personal operators, using the AMS command `\DeclareMathOperator` will do the job; see the [typeface](https://github.com/texstremists/Document-design/wiki/typesetting-math#typeface) section below for more details.

A specific case is the differential "d", feeding [unending debates](https://tex.stackexchange.com/questions/14821/whats-the-proper-way-to-typeset-a-differential-operator) by itself.
The ISO recommendation implementation can be found [on the repository](https://github.com/texstremists/Document-design/blob/master/unsorted/differentialSign.tex) in the form of a `\diff` command that will leave a thin space behind and no space after the d letter, typeset upright.


# Fractions

Take a look at [stackexchange thread](https://tex.stackexchange.com/questions/135725/guidelines-for-typesetting-fractions) and [Ellen Swanson's book](ftp://ftp.ams.org/pub/author-info/documentation/howto/mit-2.pdf), page 17. Here's a summary.

Stacked fractions with horizontal lines (`$\frac{a}{b}$`) tend to be systematically used, which can cause problems because of the vertical space it requires: in a paragraph, the line spacing can become ugly.
For inline text, prefer using the horizontal format `$a/b$` or the exponent version `$ab^{-1}$`. The former is strongly recommended for exponent fractions: `$x^{a/b}$` and not `$x^{\frac{a}{b}}$`.

It is also possible to typeset inline fractions with different height levels for the numerator and the denominator, such as in the % symbol. In LaTeX, the best way to do this is with the `\sfrac` macro ported from the LaTeX3 project to LaTeX2e in the `xfrac` package. Use it as `\sfrac{numerator}{denominator}`. This macro works in text mode as well as in math mode, and is well-suited to exponent fractions besides. Be aware that it requires recent developments from LaTeX3 project: those are included in standard LaTeX distributions but may not be available in some journals (as usual).

All those method to typeset fractions in text are illustrated in the example [fractions](https://github.com/texstremists/Document-design/blob/master/unsorted/fractions.tex).

# Typeface

The general typographic rule is that *the math font should be different from the text font*, so that the two cannot be confused. There are several ways to abide by this rule, and therefore several conventions. In the following, we do our best to present an unbiased overview of various conventions, to distinguish rules from habits and to provide arguments for our recommendations.

A simple and clear example of math typesetting conventions can be found on the [AMS  website](https://www.ametsoc.org/ams/index.cfm/publications/authors/journal-and-bams-authors/formatting-and-manuscript-components/mathematical-formulas-units-and-time-and-date/), the gist of which is:
- most math quantities are *italic* (barring those made of multiple characters);
- operators are typeset in roman (including the differential operator, see below).

However, this is only one example. For a very good example of another convention, see the famous [Concrete Mathematics](https://www.csie.ntu.edu.tw/~r97002/temp/Concrete%20Mathematics%202e.pdf) book, by none other than Donald Knuth himself; the 'note on notation' p. x--xi (p. 10--11 of the PDF) is a good place to start.

A convention that seems universal enough to be a rule is that two categories of words should be typographically set apart in math typesetting:
1. reserved keywords (e.g. operators, named numbers, named sets) and
2. characters not explicitly denoting a mathematical object (e.g. 'min' in `x_{min}`, 'tolerance' in `f(x) < tolerance`), which are therefore closer to text.

Category 1 is related to various conventions, depending on the keyword considered. LaTeX has many predefined operators (e.g. `\sin`); the recommended way to define your own is
```latex
\DeclareMathOperator{\operatorMacro}{nameOfTheOperator}
```
or, if you do not want to define a specific macro (not recommended), use in your document `\operatorname{nameOfTheOperator}`. Those two commands are provided by the `amsopn` package, loaded systematically by the `amsmath` package, and will adapt the font as well as provide correct spacing. See below for the specific case of the differential operator. 

Category 2 is more straightforward. Common use is to typeset those quantities in a different font shape than your mathematical objects, e.g. upright if your mathematical objects are slanted. For this, the `unicode-math` package provides the `\mathup` macro. If you cannot use `unicode-math` because you compile neither with `xelatex` nor with `lualatex`, you must use either `\mathrm{}` or `\mathsf{}`, depending on whether your current math font is serif or sans serif, respectively.
N.b. Text typeset in a math environment should use the text typeface, for which the `amsmath` package provides the macro `\text{}`.
The content of this paragraph is illustrated in [text-in-math.tex](https://github.com/texstremists/Document-design/blob/master/typefaces/text-in-math.tex), which we invite you to compile.

Conversely, mathematical objects should always be typeset in math font, even within the text. Therefore,
```latex
Allan claimed in 2007 that the value of k should remain close to 3000.
```
is an example of bad typesetting. A corrected version would be
```latex
Allan claimed in 2007 that the value of $k$ should remain close to $3000$.
```
If you use the recommended `siunitx` package, then you can replace `$3000$` with `\num{3e3}`.

The pairing of two different typefaces (text and math) is not a trivial issue; fortunately, there exist many typefaces available to LaTeX which contain matching text and math fonts (e.g. Latin Modern, Libertinus, kpfonts, most of TeX Gyre typefaces). You can find a showcase of available free OpenType serif math typefaces at the end of [fontastic.pdf](https://github.com/texstremists/Document-design/blob/master/typefaces/fontastic.pdf), and another of sans serif math typefaces in [sans-serif-math_showcase.pdf](https://github.com/texstremists/Document-design/blob/master/typefaces/sans-serif-math_showcase.pdf); this latter one is well-complemented by that [other example](http://www.logicmatters.net/resources/pdfs/MathFonts.pdf) of typefaces for presentations.

## Differential operator definition
It should be typeset so as to distinguish it from an object named 'd' (see above). If math are typeset in italic shape, the most common choice is to typeset it in upright shape. We recommend two alternative definitions, depending on how much space you want between the operator and its target.

For normal operator spacing (such as with `\sin x`), use
```latex
\DeclareMathOperator{\diff}{d} 
```

So far, we merely applied what was said above. This section exists because some find that the previous definition sets too large a space between the operator and its target. To set only a thin space, use
```latex
\newcommand{\diff}{\operatorname{d}\!}
```

In any case, the macro is used instead of 'd'. We highly recommend that you look at the example file [differential-operator.tex](https://github.com/texstremists/Document-design/blob/master/unsorted/differential-operator.tex) to compare the different solutions, along with some other definitions that we recommend against.

To typeset the differential operator in italic shape, replace `d` with `\mathit{d}` in any of the definitions above.

# Punctuation
It is often that equations are displayed without punctuation.
[Physical review style and notation guide](https://forms.aps.org/author/styleguide.pdf) suggest that:
>Even though displayed math is separated by space from
the running text **it still is a part of that text** and needs to
be punctuated accordingly.

That makes sense.

# Bold series
This is a recurrent issue. According to [this](https://tex.stackexchange.com/a/596) and the documentation of the [amsbsy](https://ctan.org/pkg/amsbsy) package, the recommended way is to use the `\pmb` macro from the [bm](https://ctan.org/pkg/bm) package; e.g. `v_x\pmb{e}_x`.

N.b. the above applies motly to `latex` and `pdflatex` engines. With `xelatex` and `lualatex`, the [unicode-math](https://ctan.org/pkg/unicode-math) package provide better option, such as `\symbf`. See its documentation for more details.

# Clever equation numeration

To remove numerotation on equations not referred to in the document, use [mathtools's](https://ctan.org/pkg/mathtools) `showonlyrefs` option:
```latex
\usepackage[showonlyrefs]{mathtools}
```
or
```latex
\usepackage{mathtools}
\mathtoolsset{showonlyrefs}
```

Should you encounter compatibility issues (e.g. with [cleveref](https://ctan.org/pkg/cleveref)), an alternative is the [autonum](https://ctan.org/pkg/autonum) package. N.b. this package removes starred display math environments such as `align*`.
