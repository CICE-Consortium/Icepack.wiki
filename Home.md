
# **Welcome to the [Icepack](https://github.com/CICE-Consortium/Icepack) wiki!**

*This page is under construction, as is the code, documentation, and testing infrastructure*

This repository contains the Icepack sea ice column physics code, which has been split out from the [CICE](https://github.com/CICE-Consortium/CICE) sea ice numerical model.  CICE includes Icepack as a git submodule. 

## Release Notes  
Code documentation is included within each code repository, and links to data and other information can be found on the wiki pages of each repository.  
 
Prior release info is linked from https://github.com/CICE-Consortium/CICE/wiki

## User and Developer Guides
Comprehensive information about the current version of Icepack is found in the [online and searchable documentation](https://cice-consortium.github.io/Icepack/), including a 
["Quick Start" section](https://cice-consortium.github.io/Icepack/intro/quickstart.html), a [science guide](https://cice-consortium.github.io/Icepack/science_guide/index.html), a [user guide](https://cice-consortium.github.io/Icepack/user_guide/index.html), and a [developer guide](https://cice-consortium.github.io/Icepack/developer_guide/index.html).  Note that the Table of Contents can be accessed at any point by clicking the upper left hand "Icepack 1.0 documentation" link.

[CICE Git and Workflow Guide](https://docs.google.com/document/d/1rR6WAvZQT9iAMUp-m_HZ06AUCCI19mguFialsMCYs9o) (includes instructions for working with Icepack)

The [About-Us repository](https://github.com/CICE-Consortium/About-Us) and [wiki](https://github.com/CICE-Consortium/About-Us/wiki) contain additional information, including contact information and instructions for code developers.

To port Icepack to your machine, you may do the following:
1.  Install external software.
+ a Fortran compiler
+ gnuplot ??? (for visualization of test results)
2.  Download Icepack.  We recommend using github to interact with the Consortium; other download options are listed in the [README.md](https://github.com/CICE-Consortium/Icepack/blob/master/README.md) file.
+ fork the Icepack repository
+ clone the code as described in the [CICE Git and Workflow Guide](https://docs.google.com/document/d/1rR6WAvZQT9iAMUp-m_HZ06AUCCI19mguFialsMCYs9o)
3. Follow instructions as in the ["Quick Start" section](https://cice-consortium.github.io/Icepack/icepack_1_introduction.html#quick-start) of the documentation.
4. Download and untar the [forcing data](ftp://ftp.cgd.ucar.edu/archive/Model-Data/CICE/Icepack_data.tar.gz) to the location defined in the scripts (ICEPACK_MACHINE_INPUTDATA in the env file), for basic testing.

Icepack is also downloaded automatically when CICE is cloned.  We recommend making changes to Icepack via a separate repository rather than using the version linked as a CICE submodule.

## Testing
More detailed information is available on the [Testing-Icepack](https://github.com/CICE-Consortium/Icepack/wiki/Testing-Icepack) page including information about setting up standard tests (e.g. regression, restart) and obtaining near-surface forcing data is found here.

## CICE Community Discussion
A community [bulletin board](https://bb.cgd.ucar.edu/forums/cice-consortium-model-development) has been set up for the CICE-Consortium community to discuss model development including bugs, diagnostics, and future directions. There are subforums for discussion of particular topics (e.g. repository questions) as well as a general forum. These forums will be monitored by consortium members but are open to the general community. To start or respond to a discussion topic users will need to create an account by clicking the "Login" button at the top of the page and then following the directions under "Create new account."


