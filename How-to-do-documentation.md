Dear documentation writers!

In ESPResSo++ we write documentation using the Sphinx package. Each class you are
documenting has a .py, .cpp and .hpp files. The most important file for you is the python one: Write your documentation between triple quotes near the start of the .py file, in Sphinx format (as explained in detail on the next page). Sphinx can then be used to automatically transform this into html files for online documentation and LaTeX files for the pdf manual.

HOW TO CHECK WHAT YOU’VE DONE IN DOCUMENTATION?

`$ cd ESPRESSOPP-HOME/doc/ug`

(ug means user’s guide and I wont tell you that there is another folder named ‚dg’) and running

`$ make html`

(there is a Makefile where you can look at other possible options). This command will produce documentation in the folder _build/html/ (you can see documentation in the web browser, opening index.html)

to produce a nice ESPResSo.pdf run

`$ make latex`

`$ cd _build/latex/`

`$ make all-pdf`

As usual with `make` you can also do `make clean`. I would recommend doing it often, as sometimes the changes you make to python files are now shown after `make` because of the cached data.