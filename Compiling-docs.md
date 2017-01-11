To compile html documentation on your machine you have to:

1. Compile ESPP normally

2. `source ESPRC`

3. `cd doc/ug` [user guide folder]

4. `make html`

5. open `_build/html/index.html` in your browser for example, `firefox _build/html/index.html`

To get rid of the generated files: `make clean`