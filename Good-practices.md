This page lists good practices, mostly related to LaTeX. Here "good practices" means something that would objectively make life (i.e. work) easier or output better without significant disturbance in workflow or desired result (e.g. not "use Vim" or "write in double columns").

# Packages
Packages that could be loaded by default and work almost just by loading them: they do not require much work or learning (e.g. not siunitx or pgfplots). Precise why and when use them.

- `lmodern`: if you use LaTeX default typeface, Computer Modern, you should load this package. This is basically an updated and improved version of Computer Modern. It looks the same as Computer Modern, but its advantages include extended character set, better accent placement, better hinting [need help to extend this list]. See [this comparison](https://tex.stackexchange.com/a/1393).
- `mleftright`: If you use \left and \right for automatic delimiter size, then you should now that they add extra space left and right. This is generally considered a bad behaviour, which this package has been created to fix. It provides alternative commands \mleft and \mright to be used instead of \left and \right: same behaviour with spacing issue fixed. See package documentation for explanation and illustration of this issue.
- `nag`: this package warns you whenever you use something (macro, package, etc.) deprecated or advised against. It has no effect on the output, it only issues warnings in the compilation log. The recommended way to load it (from its documentation) is before the \documentclass macro with
`\RequirePackage[l2tabu, orthodox]{nag}`.
- `microtype`: improves LaTeX's default typesetting abilities. Although it grants the user extensive control over typography, the mere act of loading improves outputs in many small ways (see its documentation for examples). Performance is engine-dependent, but only `latex` is not supported.
- `hyperref`: it makes references (both internal and external) into clickable links, for PDF output only. It provides many customisation options, but its default behaviour is useful enough in itself to justify its mention here. Incompatibility issues with other packages are possible yet unlikely, and probably documented.
- `babel`: tweaks typography settings according to a language's typography rule. Its modifications are many, see its documentation for an better explanation. Multilingual documents are supported, but require some learning from the documentation. It is widely supported and compatible. Load it with
`\usepackage[choseLanguage]{babel}`
N.B. Although `french` and `english` options are supported, those are not languages but aliases (to `francais` and `american`, respectively). 
- `csquotes`: provides the \enquote macro for well-formatted quotation marks consistent with the language set with `babel`. Usage: `\enquote{quoted text}`. Some bibliography compositors (biblatex for sure) use it, if loaded, to typeset references consistently with the body of the document (and its language).

See also [this big-list](https://tex.stackexchange.com/questions/553/what-packages-do-people-load-by-default-in-latex) on tex.stackexchange.

# Coding
Some advices specific to source code editing. These may change your workflow somewhat.

- Use [version control](https://en.wikipedia.org/wiki/Version_control).
- Use an editor with syntax highlighting, automatic indentation and code folding.
- Write only one sentence per line: this makes version comparisons (e.g. from version control) easier to read.

See also answers to [this question](https://tex.stackexchange.com/questions/40775/are-there-any-coding-style-guidelines-for-latex) on tex.stackexchange.

# Remove unused references
[checkcite](https://ctan.org/pkg/checkcites) is a useful program to detect unused or undefined bibliography references. It is distributed in both MiKTeX and TeX Live. Its utilisation is very simple, and you can display a short help with
`checkcites -h`
Here is its basic use for myfile.tex and BibTeX (to be run from the same directory):
`checkcites myfile`
If you processed your .bib file with Biber, use instead:
`checkcites -b biber myfile`
N.B. Your document must be compiled, since checkcites relies on myfile.aux or myfile.bcf. For more details, see its manual: either on [CTAN](http://mirrors.standaloneinstaller.com/ctan/support/checkcites/checkcites-doc.pdf) or with `texdoc checkcites`.
