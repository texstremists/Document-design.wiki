**Contents**

   * [Presentation slides](#presentation-slides)
      * [Beamer](#beamer)
         * [Beamer-clock](#beamer-clock)
         * [Beamer fragile frame option](#beamer-fragile-frame-option)
         * [Dark beamer themes](#dark-beamer-themes)
         * [Metropolis: enlarge your progression bar](#metropolis-enlarge-your-progression-bar)

## Beamer

### Beamer-clock
A beamer command displaying the slides advancements in the form of a minimalistic clock:

![](https://i.imgur.com/YDL258S.gif)

This command takes advantage of the fact that beamer page counters can be used to compute fractions in a `tikz` environment.

```latex
% Include somewhere in your preamble
\newcommand{\myBeamerClock}[2]{
    % #1 is the radius of the clock
    % #2 is the vertical shift for inline placement
    \tikz[baseline=#2]{
        \filldraw (0,0) -- (0,#1) arc (90:(90-\insertframenumber/(\inserttotalframenumber)*360):#1);
        \draw (0,0) circle (#1);
    }
}
```
- By default, the center of the clock will be aligned on the text baseline which may look unbalanced. The second argument allows you to fix this the way you want.
- You might need to call `\usepackage{appendixnumberbeamer}`
  so that the total frame number stops at `\appendix`.

You can then use it, as an example, in your footer next to the frame number (see gif above) or in section title pages:

```tex
% Example of use
\AtBeginSection[]{
  \begin{frame}
    \centering\usebeamerfont{section page}
    section \insertsectionnumber{}
    \myBeamerClock{1ex}{-1ex}
    \insertsection
  \end{frame}
}
```
Colors always adapt to your beamer theme `fg` and `bg` settings.

### Beamer `fragile` frame option
If one tries to use verbatim text inside a **frame** environment, cryptic error messages are the result. Providing the `fragile` option to the environment solves this issue.
This blog post explains why: http://pbelmans.ncag.info/blog/2011/02/20/why-latex-beamer-needs-fragile-when-using-verbatim/


### Dark beamer themes:
- [solarized](https://github.com/texstremists/Document-design/blob/master/presentations/beamercolorthemesolarizeddark.sty)
- [zenburn](https://github.com/texstremists/Document-design/blob/master/presentations/beamercolorthemezenburn.sty)

### Metropolis: enlarge your progression bar
The beamer theme [metropolis](https://ctan.org/pkg/beamertheme-metropolis) has a nice progression. In some situations, however, its default thickness is too thin for it to be seen. There are several progression bars, depending on the options passed to the package, and here are the related lengths
```latex
\metropolis@titleseparator@linewidth
\metropolis@progressonsectionpage@linewidth
\metropolis@progressinheadfoot@linewidth
```

To set one to 1pt (e.g.), use
```latex
\makeatletter
\setlength{\metropolis@progressinheadfoot@linewidth}{1pt}
\makeatother
```
