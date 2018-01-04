## Getting Started

### What are sphinx and reStructuredText (RST)?

The CICE documentation is written using reStructuredText (RST) markup language. ReStructuredText is a markup language, like HTML, markdown or latex. Sphinx is a python tool for publishing RST documents in other formats such as HTML and PDF.

### What is expected of me to change Icepack documentation?

We expect that if you need to add or modify documentation for Icepack that you will be able to modify the RST source files and generate HTML using Sphinx. We are able to assist you in this process if necessary, but you should be able to make your documentation changes yourself and test the HTML generated. We will review it on a Pull Request to verify it is working properly and consistent with the rest of the Icepack documentation format.

We do not expect you to generate a PDF of your documentation changes and include this as part of a pull request. Updated PDF documentation will be generated for each new release. 

### Where are the documentation files kept?

The rst source files for generating html are stored in the master branch of the Icepack repository under /doc/source/. 

The html generated from these rst files is stored in the gh-pages branch of the Icepack repository and accessible from the URL [https://cice-consortium.github.io/Icepack](https://cice-consortium.github.io/Icepack). Note that the gh-pages branch of the Icepack repository has *only* the Sphinx generated HTML documentation and nothing else. 

A PDF of the latest release documentation is available in the master branch at /doc/CICE-Consortium-Icepack.pdf. 

## RST

### Modifying RST files

Open the RST file using a text editor and make the changes necessary. Note that from the [Icepack HTML] (https://cice-consortium.github.io/Icepack) there is a link called "Show Source" on the left hand column that will show you the RST source code for the HTML you are viewing. This is a good way to see the syntax for tables, equations, linking references, labeling tables or figures, and correctly identifying documentation sections or subsections.

Here are some basic resources for using RST files:
* [RST Primer] (http://www.sphinx-doc.org/en/stable/rest.html)
* [RST Syntax] (https://wiki.typo3.org/ReST_Syntax)
* [RST tables] (http://www.sphinx-doc.org/en/stable/rest.html#tables) - Note that tables can be tricky in Sphinx and we prefer using [comma separated tables] (http://docutils.sourceforge.net/docs/ref/rst/directives.html#csv-table) when possible.

## Sphinx

### Software required for Sphinx HTML generation

* Install sphinx on your local machine. See [Installing sphinx] (http://www.sphinx-doc.org/en/stable/install.html) for details.

* [Sphinx (including how to get Sphinx)] (http://www.sphinx-doc.org/en/stable/)

 

## Sphinx workflow

Here are the steps for working with the NCAR/CICE documentation:

* make sure sphinx is installed on your local machine. See [Installing sphinx] (http://www.sphinx-doc.org/en/stable/install.html) for details.

* clone the gh-pages branch to your local machine

  > git clone -b gh-pages https://github.com/NCAR/CICE.git

* edit the *.rst pages of interest in the ~/CICE/doc/source directory

* generate the html pages using sphinx by running make in the ~/CICE/doc directory
Note: you may need to update your PATH environment variable to include the 
path to the sphinx-build script. On the mac, the default location for this script is python-packages/bin/sphinx-build

  > make html
 
* For Windows (to perform the make):   

  > sphinx-build -b html sourcedir builddir 

* view your changes in a local browser window using::

  > open ~/CICE/doc/build/html/index.html

* push changes back to the github gh-pages branch.

  > git push origin gh-pages

The resulting URL with the html generated pages is:

[https://ncar.github.io/CICE/doc/build/html/index.html] (https://ncar.github.io/CICE/doc/build/html/index.html)

## Avoiding Conflicts

* Feel free to generate the html locally as often as you want, but do not commit the regenerated html yet

* When you're finished with your changes, from the doc subdirectory:

      git checkout -- doc/build

this resets the generated html to whatever it was on the remote

* Do the following in rapid succession to avoid conflicts:

      git pull
      make html
      git add ...
      git commit -m "Update html"
      git push
