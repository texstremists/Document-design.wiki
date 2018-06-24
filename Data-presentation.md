Recommendations and references on how to best present scientific data.

# General

See this general notice about scientific data presentation inspired by the works of Edward Tufte and William S. Cleveland: parts [1](https://www.doc.govt.nz/documents/science-and-technical/docts32.pdf), [2](https://www.doc.govt.nz/documents/science-and-technical/docts32a.pdf), [3](https://www.doc.govt.nz/documents/science-and-technical/docts32b.pdf) and [4](https://www.doc.govt.nz/documents/science-and-technical/docts32c.pdf)


# Colours

Matplotlib has a [great explanation](https://matplotlib.org/users/colormaps.html) on how and why choose a particular colourmap. They also provide four well-designed ones: viridis, plasma, inferno and magma.

As for discrete colour palettes, Paul Tol proposes a lot a well-explained ressources, first in his famous [technical note](https://personal.sron.nl/~pault/colourschemes.pdf) and then in his [blog](https://personal.sron.nl/~pault/). N.B. the LaTeX package `pgfplotsthemetol` define one of Tol's palette, the code of which can also be found in the Metropolis beamer theme's manual (§ 8.6, p. 47 as of v.1.2).


# Using PSfrag
PSfrag is a latex package which can replace a "tag" in an `.eps` file with an arbitrary latex construction. The working example is given in it's [documentation](https://ctan.crest.fr/tex-archive/macros/latex/contrib/psfrag/pfgguide.pdf) section 7. Here are few considerations that one might take while using this package. 
* The figure should be an `.eps` file. Generally, there are no issues while exporting `.eps` from Matlab however with some commands, for instance ```set(gcf,'Color','red')```, it exports figure as a binary file. So, these files should be opened with some text editor to check whether they are actually vector graphics or contains binary data just as in `.png` and `.jpg`.
* PSfrag also works with `.eps` files exported from graphic software with GUI for example [Inkspace](https://inkscape.org/en/), [Xfig](http://mcj.sourceforge.net/), etc. 
* To compile a document in an IDE such as TexStudio `DVI->PS->PDF Chain` should be used. 
* Compiling a document in `terminal` does not create extra `-converted-to-.pdf` files. To compile in the `terminal` first do `latex filename.tex` then `dvips -Ppdf -t a4 filename.dvi` and finally `ps2pdf -dEmbedAllFonts=true filename.ps`. You can check options for `dvips` and `ps2pdf` packages using `man` command in terminal.
