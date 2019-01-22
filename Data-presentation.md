Recommendations and references on how to best present scientific data.

# General

See this general notice about scientific data presentation inspired by the works of Edward Tufte and William S. Cleveland: parts [1](https://www.doc.govt.nz/documents/science-and-technical/docts32.pdf), [2](https://www.doc.govt.nz/documents/science-and-technical/docts32a.pdf), [3](https://www.doc.govt.nz/documents/science-and-technical/docts32b.pdf) and [4](https://www.doc.govt.nz/documents/science-and-technical/docts32c.pdf)


# Colours

Matplotlib has a [great explanation](https://matplotlib.org/users/colormaps.html) on how and why choose a particular colourmap. They also provide four well-designed ones: viridis, plasma, inferno and magma.

As for discrete colour palettes, Paul Tol proposes a lot a well-explained ressources, first in his famous [technical note](https://personal.sron.nl/~pault/data/colourschemes.pdf) and then in his [blog](https://personal.sron.nl/~pault/). N.B. the LaTeX package `pgfplotsthemetol` define one of Tol's palette, the code of which can also be found in the Metropolis beamer theme's manual (§ 8.6, p. 47 as of v.1.2).


# Using PSfrag

PSfrag is a LaTeX package which can replace a "tag" (i.e. string of characters) in an `.eps` file with an arbitrary LaTeX code. The working example is given in its [documentation](http://mirrors.ctan.org/macros/latex/contrib/psfrag/pfgguide.pdf) section 7. Here are a few considerations that one might take while using this package. 
* Image format: The figure should be an `.eps` file.
  * Generally, there are no issues while exporting `.eps` from Matlab; however, some commands make it export as a binary file (for instance `set(gcf,'Color','red')`). So, these files should be opened with some text editor to check whether they are actually vector graphics or contain binary data just as in `.png` and `.jpg`.
  * PSfrag also works with `.eps` files exported from graphic software such as [Inkscape](https://inkscape.org/en/) or [Xfig](http://mcj.sourceforge.net/). 
* Compilation: PSfrag requires the `latex` compiler.
  * The manual (i.e. from terminal) process is
  ```
  latex filename.tex
  dvips -o newfilename.ps filename.dvi
  ps2pdf newfilename.ps
  ```
  Look up the options of these commands with `man` (e.g. `man dvips`).
  * Many LaTeX IDE (such as TexStudio) call this building process 'DVI->PS->PDF Chain'.
  * *Warning*: this may not be your usual build process. If you do not know which compiler you use, then it probably is `pdflatex`. Consequently, features you are used to and rely on may not be compatible with the `latex` compiler. Incompatible features comprise the `hyperref` and `microtype` packages, and the capacity to include pdf files into your document (see answers to [this question](https://tex.stackexchange.com/questions/349/what-is-the-practical-difference-between-latex-and-pdflatex) on TSE). While there is no 'default' LaTeX compiler, `pdflatex` is generally the reference standard (see [this answer](https://tex.stackexchange.com/questions/2811/is-there-any-reason-to-compile-to-dvi-rather-than-pdf-these-days) on TSE).
