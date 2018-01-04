## Getting Started

### What are sphinx and reStructuredText (RST)?

The CICE and Icepack documentation is written using reStructuredText (RST) markup language. ReStructuredText is a markup language, like HTML, markdown or latex. Sphinx is a python tool for publishing RST documents in other formats such as HTML and PDF.

### What is expected of me to change the documentation?

We expect that if you need to add or modify documentation that you will be able to modify the RST source files and generate HTML using Sphinx. We are able to assist you in this process if necessary, but you should be able to make your documentation changes yourself and test the HTML generated. We will review it on a Pull Request to verify it is working properly and consistent with the rest of the documentation format.

We do not expect you to generate a PDF of your documentation changes and include this as part of a pull request. Updated PDF documentation will be generated for each new release. 

### Where are the documentation files kept?

The rst source files for generating html are stored in the master branch of the repository under /doc/source/. 

The html generated from these rst files is stored in the gh-pages branch of the repository and accessible from the URL to the linked, searchable User's Guide  on the [Main Wiki Page](https://github.com/CICE-Consortium/Icepack/wiki). Note that the gh-pages is an orphan branch of the repository and has *only* the Sphinx generated HTML documentation and nothing else. 

A PDF of the latest release documentation is available in the master branch at /doc/CICE-Consortium-*.pdf. 

## RST

### Modifying RST files

Open the RST file using a text editor and make the changes necessary. Note that from the User's Guide documentation (see link above) there is a hyperlink called "Show Source" on the left hand column that will show you the RST source code for the HTML you are viewing. This is a good way to see the syntax for tables, equations, linking references, labeling tables or figures, and correctly identifying documentation sections or subsections.

Here are some basic resources for using RST files:
* [RST Primer1] (http://www.sphinx-doc.org/en/stable/rest.html) and [RST Primer2] (http://docutils.sourceforge.net/docs/user/rst/quickstart.html)
* [RST Syntax] (https://wiki.typo3.org/ReST_Syntax)
* [RST tables] (http://www.sphinx-doc.org/en/stable/rest.html#tables) - Note that tables can be tricky in Sphinx and we prefer using [comma separated tables] (http://docutils.sourceforge.net/docs/ref/rst/directives.html#csv-table) when possible.

## Sphinx

### Software required for Sphinx HTML generation

Install sphinx on your local machine. See [Sphinx](http://www.sphinx-doc.org/en/stable/) or [Installing Sphinx] (http://www.sphinx-doc.org/en/stable/install.html) for details.

### Setting up Sphinx for the Consortium

You will need to use the conf.py file associated with the CICE-Consortium. This is found under /doc/source/conf.py and can be checked out of the repository. 

To use linked references 

### Sphinx workflow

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

## Other Tips and Tricks

### Converting LaTeX to RST

If you start from a LaTeX (*.tex) document you will need to convert this to the restructured
text (*.rst) format that sphinx requires. A handy tool to do this is pandoc, which you can 
install quickly and run from the command line. See here: http://pandoc.org/getting-started.html
The basic syntax is that at the command line you enter:
> pandoc NAMEIN.tex -f latex -t rst -s -ou NAMEOUT.rst
From here you can just start editing the NAMEOUT.rst files directly for sphinx. Note that this
did a beautiful job of converting the text, equations, and many tables. However, equation
numbering, section linking, references, figures, and some tables required more hands on care
to be sure they render correctly. 
- Note: pandoc requires that the .tex files be in utf-8 encoding. To easily do this open the *.tex
document in Emacs then do ctrl-x ctrl-m f and you will be prompted to enter encoding type. Just
type in utf-8 and hit enter. Then save with ctrl-x ctrl-s . You are done and the document can be
converted with panda.

### Converting RST to PDF

ADD INFO HERE

### Creating an orphan branch

To create documentation for a repository on GitHub we want to create an orphan branch for that
repository. An orphan branch is a branch that has no history in common with the master repo off
of which it was forked. In this case, the purpose for this is that the html pages created by 
sphinx will exist in the orphan branch while the source *.rst code used to create the html exists
in the master repository. This way changes to the source code go into the evolving repository, but
changes to the html are isolated to the orphan branch and when you try to merge it avoids conflicts
related to the html that aren’t always caught by GitHub and could cause the documentation to break.

To create an orphan branch, you will need owner status for a repository. Steps to create orphan branch:
On GitHub website create personal fork of the repo you’re interested in
On GitHub website from your fork, get link for the repository
On local machine:
> git clone URL
> git branch --l
> git checkout --orphan gh-pages
(creates the orphan branch gh-pages from master. Should have all documents in master to start)
> git rm -rf .
(removes everything in this repository. i.e. we are making it so their histories diverge)
> git status .
(check if all the files are gone)
> git echo “Documentation link goes here” > README.md
(it’s still nice to have a readme file)
> git add README.md
(this is all that will be in the branch)
> git commit -m “Initial commit to create gh-pages branch of repo”
> git remote --v
(get list of remote repositories and links. Should show your personal fork as “origin”)
> git push origin gh-pages
(adds the orphan branch to your local fork but not the original repo from which you forked)
> git remote add upstream URL
(add the URL for the original repository as your “upstream” repository. Get this from Github website)
> git remote --v
(verify that you now have an upstream remote URL too)
> git branch --l
(verify you are on the gh-pages branch only so that these changes will be pushed)
**** BE CAREFUL ****
> git push upstream gh-pages
(this pushes the gh-pages branch to the upstream repo. You may also want to try doing a pull request instead so that
others have a chance to look at what you’ve done. I did it both ways, I’d prefer the pull request method for the future).

Now you have set up the orphan branch, but you need to build the sphinx stuff for it:
> git checkout master 
(switch to master branch in order to set up doc/source directory it will use and other sphinx stuff)
> cd doc
> mkdir source
> sphinx-quickstart 
(Your local machine will prompt you with interactive options to choose. I had Alice B.’s guidance to do this but could look at an old conf.py file to see what options were chosen. You only do this once for a repo but conf.py can be changed later on).
make/copy .gitignore from CICE repo to the main Icepack repository. Want to ignore html code when pushing to master branch. Also want to ignore emacs backup files (*~).
> git status
(should show the files conf.py, .gitignore, others? to initialize the sphinx stuff)
> git add .
> git commit -m “Initial setup for sphinx documentation”
> git push origin master
(push pages to your local master. Then either push upstream if you are an owner or *preferably* do a pull request to merge with the original repository)

