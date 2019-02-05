**Contents**

   * [Submitting with biblatex](#submitting-with-biblatex)
   * [Adding custom text to a bibliography entry](#adding-custom-text-to-a-bibliography-entry)

# Submitting with biblatex
With (natbib+)bibtex, the content of the .bbl file can be copied into the .tex before submission. This prevent any mishap with bibliography compilation.
This is all the more relevant with biblatex+biber, since it is rarely supported by journals.
To do the same with this combination, use the following code ([source](https://tex.stackexchange.com/questions/12175/biblatex-submitting-to-a-journal)).

```latex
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


# Adding custom text to a bibliography entry

Some authors' course notes contain additional comments in the references (e.g. why he/she recommends that particular book). It can be achieved by adding the `note = {your note, which can contain e.g. new line (\\) and italic (\textit) type}` line to the bib entry.
