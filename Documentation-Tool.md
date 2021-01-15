# Documentation Tool:  Sphinx
### Installation Process:
**Try:** <br/>
``easy_install -U sphinx``

### Sphinx QuickStart
To get started, cd into the documentation directory and type:<br/>
$ sphinx-quickstart

Please enter values for the following settings
(just press Enter to accept a default value, if
one is given in brackets)

### Then you should get:
Finished: An initial directory structure has been created.

You should now populate your master file .\source\index.rst and create other documentation
source files. Use the sphinx-build command to build the docs, like so:
   sphinx-build -b builder .\source .\build
where "builder" is one of the supported builders, e.g. html, latex or linkcheck.

### Bold and italics are done like this:
``**bold** and *italics*``

### Lists:
``* A thing.``<br/>
``* Another thing.``<br/>
<br/>
``or``<br/>
<br/>
``1. Item 1.``<br/>
``2. Item 2.``<br/>
``3. Item 3.``<br/>
<br/>
``or``<br/>
<br/>
``- Some.``<br/>
``- Thing.``<br/>
``- Different``<br/>
<br/>
**which render as:**<br/>

A thing.<br/>
Another thing.<br/>
or<br/>

Item 1.<br/>
Item 2.<br/>
Item 3.<br/>
or<br/>

Some.<br/>
Thing.<br/>
Different.<br/>

### Headers:
``H1 -- Top of Page Header``<br/>
``************************``<br/>
There should only be one of these per page and this will also -- when
converting to pdf -- be used for the chapters.<br/>

``H2 -- Page Sections``<br/>
``===================``<br/>

``H3 -- Subsection``<br/>
``----------------``<br/>

``H4 -- Subsubsection``<br/>
``+++++++++++++++++++``<br/>

### Tables:
**COMPLEX TABLE:**<br/>

``+------------+------------+-----------+``<br/>
``| Header 1   | Header 2   | Header 3  |``<br/>
``+============+============+===========+``<br/>
``| body row 1 | column 2   | column 3  |``<br/>
``+------------+------------+-----------+``<br/>
``| body row 2 | Cells may span columns.|``<br/>
``+------------+------------+-----------+``<br/>
``| body row 3 | Cells may  | - Cells   |``<br/>
``+------------+ span rows. | - contain |``<br/>
``| body row 4 |            | - blocks. |``<br/>
``+------------+------------+-----------+``<br/>

**SIMPLE TABLE:**<br/>

``=====  =====  ======``<br/>
``   Inputs     Output``<br/>
``------------  ------``<br/>
``  A      B    A or B``<br/>
``=====  =====  ======``<br/>
``False  False  False``<br/>
``True   False  True``<br/>
``False  True   True``<br/>
``True   True   True``<br/>
``=====  =====  ======``<br/>

### Code:

Python code in sphinx is easy. Because we turned pygments on, all we need to do is use the :: operator at the end of a line. So:<br/>
``Documentation for the Code``<br/>
``**************************``<br/>
<br/>
``.. automodule:: an_example_pypi_project``<br/>
<br/>

``useful #1 -- auto members``<br/>
``=========================``<br/>

``This is something I want to say that is not in the docstring.``<br/>

``.. automodule:: an_example_pypi_project.useful_1``<br/>
``   :members:``<br/>

``useful #2 -- explicit members``<br/>
``=============================``<br/>

``This is something I want to say that is not in the docstring.``<br/>

``.. automodule:: an_example_pypi_project.useful_2``<br/>
``   :members: public_fn_with_sphinxy_docstring, _private_fn_with_docstring``<br/>

``.. autoclass:: MyPublicClass``<br/>
``   :members: get_foobar, _get_baz``<br/>

### Using Sphinx:
Follow the steps showed in the YouTube Video below to have an idea about how to generate documentation from python source codes using “Sphnix” documentation tool (Link Given):<br/>
Link: [Using Sphinx](https://www.youtube.com/watch?v=PJ9nM7HoQ-Y&fbclid=IwAR0STmIME5cZv0O-qqnKFojjjGu2IyjCuYAfFmpWMkWSrhkQXiSNDJ87h-0)