This page about creating graphics. It can include drawing in LaTeX but also in other kind of (preferably) open-source software.

**Contents**

   * [Drawing in LaTeX](#drawing-in-latex)
      - [TikZ](#tikz)



# Drawing in LaTeX


## TikZ

The [TikZ](https://www.ctan.org/pkg/pgf) package allows very fine control over drawing vector graphics directly in LaTeX. 

[ // ]: #  " more intro from those who understand how TikZ works "

### Examples

[ // ]: #  " might go into a dedicated wiki if there are many examples in the future "

1. *Nicer circled texts*

   Using the `\textcircled` command to typeset a circled letter (e.g. `\textcircled{1}`) has various problems:

   - it is ugly because the top of the letter touches the top of the circle

   - the circle is not enlarged when more than one letter is put into it (try `\textcircled{longer text}`)

   A remedy to this is to adjust the circle according to the baseline: https://tex.stackexchange.com/a/7045/119426. Here is a small example:

   ```latex
   \documentclass{report}
   \usepackage{tikz}
   \newcommand*\circled[1]{\tikz[baseline=(char.base)]{\node[shape=circle,draw,inner sep=0.5pt] (char) {#1};}}
   \begin{document}
      \noindnet Using the \verb|\textcircled| command: bla-bla \textcircled{1} bla-bla \\
      With the new command: bla-bla \circled{1} bla-bla.
   \end{document}
   ```

​	Note that you can also use other enclosing shapes, e.g. `rectangle`, and the tightness of the fitting shape (circle, rectangle, etc.) can also be adjusted by changing the value of `inner sep`. It would be a useful improvement to create the size of the `inner sep` in such a way that it fits the height of the text surrounding it.
