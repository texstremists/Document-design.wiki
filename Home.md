Welcome to the Document-design wiki!


# General typsetting
- [Typesetting mathematics](https://github.com/texstremists/Document-design/wiki/Typesetting-math)

# Presentation slides

[beamer-clock](https://github.com/texstremists/Document-design/blob/master/Beamer/beamer-clock/beamerClock.md): a command for a clock-like display of frame numbers in beamer.

## Beamer: `fragile` frame option
If one tries to use verbatim text inside a **frame** environment, cryptic error messages are the result. Providing the `fragile` option to the environment solves this issue.
This blog post explains why: http://pbelmans.ncag.info/blog/2011/02/20/why-latex-beamer-needs-fragile-when-using-verbatim/


## Dark beamer themes:
- [solarized](https://github.com/texstremists/Document-design/blob/master/Beamer/beamercolorthemesolarizeddark.sty)
- [zenburn](https://github.com/texstremists/Document-design/blob/master/Beamer/beamercolorthemezenburn.sty)

# Typefaces

- [fontastic](https://github.com/texstremists/Document-design/blob/master/typefaces/fontastic.tex): a file to compare many different typefaces available to LaTeX. It is unlikely that you can compile it as it is since many of these are not included in a standard LaTeX distribution; therefore, the PDF output is provided as well.
- [sans-serif-math](https://github.com/texstremists/Document-design/blob/master/typefaces/sans-serif-math.tex): A file to show different sans serif math fonts available to LaTeX. It is purportedly comprehensive, yet you are welcome to add any missing font. Its PDF outputs for every font have been concatenated into [sans-serif-math_showcase](https://github.com/texstremists/Document-design/blob/master/typefaces/sans-serif-math_showcase.pdf) for comparison purposes. 

# Templates

[label-print](https://github.com/texstremists/Document-design/tree/master/Latex/labelPrint): a LaTeX template for printing neat labels with custom size.


