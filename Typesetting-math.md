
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

The spacing of mathematical operators (`\sin`,`\cos`, *etc*.) will be automatically managed. For personal operators, using the AMS command `\DeclareMathOperator` will do the job.

A specific case is the differential "d", feeding [unending debates](https://tex.stackexchange.com/questions/14821/whats-the-proper-way-to-typeset-a-differential-operator) by itself.
The ISO recommendation implementation can be found [on the repository](https://github.com/texstremists/Document-design/blob/master/Latex/differentialSign.tex) in the form of a `\diff` command that will leave a thin space behind and no space after the d letter, typeset upright.


# Fractions

Take a look at [stackexchange thread](https://tex.stackexchange.com/questions/135725/guidelines-for-typesetting-fractions) and [Ellen Swanson's book](ftp://ftp.ams.org/pub/author-info/documentation/howto/mit-2.pdf), page 17. Here's a summary.

Stacked fractions with horizontal lines (`$\frac{a}{b}$`) tend to be systematically used, which can cause problems because of the vertical space it requires: in a paragraph, the line spacing can become ugly.
For inline text, prefer using the horizontal format $a/b$. It is strongly recommended for exponent fractions: `$x^{a/b}$` and not `$x^{\frac{a}{b}}$`.
Consider also using the exponent version `$ab^{-1}$`.

It is also possible to typeset inline fractions with different height levels for the numerator and the denominator, such as in the % symbol. In LaTeX, the best way to do this is with the `\sfrac` macro ported from the LaTeX3 project to LaTeX2e in the `xfrac` package. Use it as `\sfrac{numerator}{denominator}` or `$\sfrac{numerator}{denominator}$`; this macro works in text mode as well as in math mode. Be aware that it requires recent developments from LaTeX3 project: those are included in standard LaTeX distributions but may not be available in some journals (as usual).

# Typeface

A simple and clear set of rules can be found on [the AMS](https://www.ametsoc.org/ams/index.cfm/publications/authors/journal-and-bams-authors/formatting-and-manuscript-components/mathematical-formulas-units-and-time-and-date/#) website, and this is what people commonly agree with. In short,
- most quantities are *italic* except those made of multiple characters;
- operators are typeset in roman (including the differential operator, see below).

In LaTeX, be careful and use `\mathrm{}` or `\text{}` whenever the entity is made of multiple characters. `$\sin x$` is clearer (and looks better) than `$sin\,x$`.

## Differential operator definition
It should be typeset so as to distinguish it from a variable named d, e.g. If math are typeset in italic shape, the most common choice is to typeset it in roman shape.
We suggest to define \diff in the preamble with
`\newcommand*{\diff}{\mathop{}\!\mathrm{d}}`,
then use it as, e.g.
`$\int_{\Gamma} f(s) \diff s$`.
Note that `\mathop{}\!` is here to ensure correct spacing [reference needed].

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
