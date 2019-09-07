This page lists good practices, mostly related to LaTeX. Here "good practices" means something that would objectively make life (i.e. work) easier or output better without significant disturbance in workflow or desired result (e.g. not "use Vim" or "write in double columns").

[Note: Since most of the wiki is dedicated to good practices, this page may end up broken down into separate pages, each dedicated to a specific topic]

**Contents**

   * [Packages](#packages)
      * [No-brainer packages](#no-brainer-packages)
      * [Advanced packages](#advanced-packages)
   * [Coding](#coding)
   * [Detect unused references](#detect-unused-references)
   * [Check LaTeX code](#check-latex-code)

# Packages

## No-brainer packages
Packages that could be loaded by default and work almost just by loading them: they do not require much work or learning (e.g. not siunitx or pgfplots). The only possible reasons not to use one would be:
- it does not affect your document;
- compatibility issue (e.g. with a journal).
  To contributors: why and when use them.

- [lmodern](https://ctan.org/pkg/lmodern): if you use LaTeX default typeface, Computer Modern, you should load this package. This is basically an updated and improved version of Computer Modern. It looks the same as Computer Modern, but its advantages include extended character set, better accent placement, better hinting [need help to extend this list]. See [this comparison](https://tex.stackexchange.com/a/1393).
- [mleftright](https://ctan.org/pkg/mleftright): If you use \left and \right for automatic delimiter size, then you should now that they add extra space left and right. This is generally considered a bad behaviour, which this package has been created to fix. It provides alternative commands \mleft and \mright to be used instead of \left and \right: same behaviour with spacing issue fixed. See package documentation for explanation and illustration of this issue.
- [nag](https://ctan.org/pkg/nag): this package warns you whenever you use something (macro, package, etc.) deprecated or advised against. It has no effect on the output, it only issues warnings in the compilation log. Its documentation recommend to load it before the \documentclass macro with
  `\RequirePackage[l2tabu, orthodox]{nag}`.
- [microtype](https://ctan.org/pkg/microtype): improves LaTeX's default typesetting abilities. Although it grants the user extensive control over typography, the mere act of loading it improves outputs in many small ways (see its documentation for examples). Performance and features are engine-dependent, but only `latex` is not supported.
- [hyperref](https://ctan.org/pkg/hyperref): it makes references (both internal and external) into clickable links, for PDF outputs only. It provides many customisation options, but its default behaviour is useful enough in itself to justify its mention here. Incompatibility issues with other packages are possible yet unlikely, and probably documented.
- [babel](https://ctan.org/pkg/babel): tweaks typography settings according to a language's typography rule. Its modifications are many, see its documentation for an better explanation. Multilingual documents are supported, but require some learning from the documentation. It is widely supported and compatible. Load it for 'chosenLanguage' with
  `\usepackage[chosenLanguage]{babel}`.
  N.b. although `french` and `english` options are supported, those are not languages but aliases (to `francais` and `american`, respectively).
- [csquotes](https://ctan.org/pkg/csquotes): provides the `\enquote` macro for well-formatted quotation marks consistent throughout the document and with the language set with `babel`. Usage: `\enquote{quoted text}`. It handles [nested quotations](https://en.wikipedia.org/wiki/Quotation_mark#Summary_table) too. Some bibliography compositors (biblatex for sure) use it, if loaded, to typeset references consistently with the body of the document (and its language).

See also [this big-list](https://tex.stackexchange.com/questions/553/what-packages-do-people-load-by-default-in-latex) on tex.stackexchange.

## Advanced packages

These are packages which require learning but provide great features definitely worth the time. Possible reasons not to use one are:
- it does not affect your document;
- compatibility issue (e.g. with a journal);
- you do not have time to learn it (yet).

[Explanations pending]

- [tikz](https://ctan.org/pkg/tikz) and [pgfplots](https://ctan.org/pkg/pgfplots): to draw and plot (see [TikZ showcase](http://www.texample.net/tikz/examples/) and [pgfplots gallery](http://pgfplots.sourceforge.net/gallery.html)). Note that it can insure consistency of your graphs with the rest of your document (with fonts, colors, references, size). Exported supported from MATLAB, GeoGebra, Gmsh.
- [siunitx](https://ctan.org/pkg/siunitx): see our section about [typesetting scientific quantities](https://github.com/texstremists/Document-design/wiki/General-typesetting#typesetting-scientific-quantities)
- [biblatex](https://ctan.org/pkg/biblatex)
- [mathtools](https://ctan.org/pkg/mathtools), [amsmath](https://ctan.org/pkg/amsmath) and [amsthm](https://ctan.org/pkg/amsthm)
- [subcaption](): reference package for creating sub-figures and sub-tables with individual captions and references.
- [cleverref](https://ctan.org/pkg/cleverref): deals with cross-references for you. Adapts reference formatting and name to the object type (equation, figure, table, etc.), manages ranges and lists in a fully customizable fashion.
- [glossaries](https://ctan.org/pkg/glossaries): unifies the definition and management of your glossary, index, acronym or symbol lists, and as many more as you want. Multi-language support and a lot of possible customizations in style ([see showcase](https://www.dickimaw-books.com/gallery/glossaries-styles/)), sorting and use; organized with different levels of complexity. 


# Coding
Some advices specific to source code editing. These may change your workflow somewhat.

- Use [version control](https://en.wikipedia.org/wiki/Version_control).
- Use an editor with syntax highlighting, automatic indentation and code folding. See this [big list](https://tex.stackexchange.com/questions/339/latex-editors-ides) on tex.stackexchange for some suggestions.
- Write only one sentence per line: this makes version comparisons (e.g. from version control) easier to read.

See also answers to [this question](https://tex.stackexchange.com/questions/40775/are-there-any-coding-style-guidelines-for-latex) on tex.stackexchange.


# Detect unused references
[checkcite](https://ctan.org/pkg/checkcites) is a useful program to detect unused or undefined bibliography references. It is distributed in both MiKTeX and TeX Live. Its utilisation is very simple, and you can display a short help with
```
checkcites -h
```
Here is its basic use for myfile.tex and BibTeX (to be run from the same directory):
```
checkcites myfile
```
If you processed your .bib file with Biber, use instead:
```
checkcites -b biber myfile
```
N.B. Your document must be compiled, since checkcites relies on myfile.aux or myfile.bcf. For more details, see its manual: either on [CTAN](http://mirrors.standaloneinstaller.com/ctan/support/checkcites/checkcites-doc.pdf) or with `texdoc checkcites`.


# Check LaTeX code

[chktex](https://ctan.org/pkg/chktex) is a program to check various errors in a LaTeX document. It is distributed by CTAN and available in both MiKTeX and TeX Live. Here are some examples of reported errors, taken from its [documentation](http://www.nongnu.org/chktex/ChkTeX.pdf):
- bad spacing after abbreviations (see [Abbreviation spacing issues](https://github.com/texstremists/Document-design/wiki#abbreviation-spacing-issue));
- mathematical operators typeset as variables (e.g. $sin x$ instead of $\sin x$);
- use of TEX primitives where LaTeX equivalents are available and recommended.

Basic usage on `file.tex`: run
```
chktex file.tex
```
in a command line from the same directory
There are many customisation options detailed in the documentation, mostly about which mistakes to report and how.

See also the `nag` package in the [list of recommended packages](https://github.com/texstremists/Document-design/wiki/Good-practices#no-brainer-packages).


# Check for dependencies

The [snapshot](https://ctan.org/pkg/snapshot) package lists the external dependencies (packages, external files) of a LaTeX document.

# Word count

[//]: # This page may not be the right place for this.

Although not actually a good practice, you may have to count the number of words, or characters, in your document. [Texcount](http://app.uio.no/ifi/texcount/) is a powerful Perl script to count words from your TeX source, with many features: counting included files, subtotal per file/section, customising output, etc. See its website for the documentation.
