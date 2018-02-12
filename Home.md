
# **Welcome to the [Icepack](https://github.com/CICE-Consortium/Icepack) wiki!**


This repository contains the Icepack sea ice column physics code, which was separated from the [CICE](https://github.com/CICE-Consortium/CICE) sea ice numerical model after CICE v5.1.2 was released.  CICE includes Icepack as a git submodule. 

## Release Notes  
Code documentation is included within each code repository, and links to data and other information can be found on the wiki pages of each repository.  
 
Release information from CICE versions prior to version 6 is contained in the [Release Notes](https://github.com/CICE-Consortium/CICE-svn-trunk/releases) links from the [CICE-svn-trunk repository](https://github.com/CICE-Consortium/CICE-svn-trunk).

Icepack releases are “functional releases” in the sense that the code runs, does not crash, passes various tests, and requires further work to establish its scientific validity. In general, users are *not* encouraged to use any of the CICE Consortium’s model configurations to obtain “scientific” results. The test configurations are useful for model development, but sea ice models must be evaluated from a physical standpoint in a couple system because simplified configurations do not necessarily represent what is actually happening in the fully coupled system that includes interactive ocean and atmosphere components.

## Documentation

Detailed and searchable online documentation of Icepack can be found at https://cice-consortium.github.io/Icepack with the following sections:
- [Quick Start](https://cice-consortium.github.io/Icepack/intro/quickstart.html), which has instructions for running the model. 
- [Science guide](https://cice-consortium.github.io/Icepack/science_guide/index.html)
- [User guide](https://cice-consortium.github.io/Icepack/user_guide/index.html) with a [Testing](https://cice-consortium.github.io/Icepack/user_guide/ug_testing.html) subsection with instructions for setting up standard tests (e.g. regression, restart).
- [Developer guide](https://cice-consortium.github.io/Icepack/developer_guide/index.html) with a [Documentation](https://cice-consoritum.github.io/Icepack/developer_guide/dg_documentation.html) subsection with instructions on how to update documentation using Sphinx along with code development.
- [Index](https://cice-consortium.github.io/Icepack/icepack_index.html)

**Note that the documentation Table of Contents can be accessed at any point by clicking the upper left hand "Icepack x.x.xx documentation" link.**
 
[CICE Git Workflow Guidance](https://github.com/CICE-Consortium/About-Us/wiki/Git-Workflow-Guidance) (includes instructions for working with Icepack)

The [About-Us repository](https://github.com/CICE-Consortium/About-Us) and [wiki](https://github.com/CICE-Consortium/About-Us/wiki) contain additional information, including contact information and instructions for code developers.

The [FAQ](https://github.com/CICE-Consortium/About-Us/wiki/FAQ) includes questions regarding both CICE and Icepack.


## Porting
To port Icepack to your machine, you may do the following:
1.  Install external software.
+ a Fortran compiler
+ gnuplot is needed only for visualization of test results using the script in Icepack
2.  Download Icepack.  We recommend using github to interact with the Consortium; other download options are listed in the [README.md](https://github.com/CICE-Consortium/Icepack/blob/master/README.md) file.
+ fork the Icepack repository
+ clone the code as described in the [CICE Git Workflow Guidance](https://github.com/CICE-Consortium/About-Us/wiki/Git-Workflow-Guidance)
3. Follow instructions as in the ["Quick Start" section](https://cice-consortium.github.io/Icepack/intro/quickstart.html) of the documentation.
4. Download and untar the [forcing data](https://github.com/CICE-Consortium/Icepack/wiki/Testing-Icepack) to the location defined in the scripts (ICEPACK_MACHINE_INPUTDATA in the env file), for basic testing.

Icepack is also downloaded automatically when CICE is cloned.  We recommend making changes to Icepack via a separate repository rather than using the version linked as a CICE submodule, unless changes to CICE must also be made concurrently.  See the [CICE Git Workflow Guidance](https://github.com/CICE-Consortium/About-Us/wiki/Git-Workflow-Guidance).

## Testing
See  [Testing Icepack](https://github.com/CICE-Consortium/Icepack/wiki/Testing-Icepack)  for links to testing information  and near-surface forcing data.  Results from our standard suite of tests can be found in the [Test Results](https://github.com/CICE-Consortium/Test-Results/wiki) repository.

## CICE Community Discussion
A community [bulletin board](https://bb.cgd.ucar.edu/forums/cice-consortium-model-development) has been set up for the CICE Consortium community to discuss model development including bugs, diagnostics, and future directions. There are subforums for discussion of particular topics (e.g. repository questions) as well as a general forum. These forums will be monitored by Consortium members but are open to the general community. To start or respond to a discussion topic users will need to create an account by clicking the "Login" button at the top of the page and then following the directions under "Create new account."


