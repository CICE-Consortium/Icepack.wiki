# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  21 Feb 2022

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/Icepack/releases): Icepack v1.3.0  (Sep 3, 2021)

**Major Changes**

**Bug fixes**

* Switch relative call location of frzmlt_bottom_lateral and neutral_drag_coeffs to compute valid CDN_ocn before being used, [#381](https://github.com/CICE-Consortium/Icepack/pull/381)

**Enhancements**

* Update namelist reading to allow namelist groups to be read in any order [#379](https://github.com/CICE-Consortium/Icepack/pull/379), [#382](https://github.com/CICE-Consortium/Icepack/pull/382)
* Fix output formatting to avoid conversion errors [#378](https://github.com/CICE-Consortium/Icepack/pull/378)
* Add logical statement to avoid use of undefined values in meltsliq [#376](https://github.com/CICE-Consortium/Icepack/pull/376)
* Update sensible and latent heat bulk formula options set by atmbndy_in.  Valid values are similarity (aka default), mixed, and constant. Update documentation [#371](https://github.com/CICE-Consortium/Icepack/pull/371)

**Documentation**

* Update documentation [#374](https://github.com/CICE-Consortium/Icepack/pull/374)
* Update version and copyright [#386](https://github.com/CICE-Consortium/Icepack/pull/386), [#387](https://github.com/CICE-Consortium/Icepack/pull/387)
* Update README.md to reflect change of default branch name from master to main in Github repository [#374](https://github.com/CICE-Consortium/Icepack/pull/374)
* Update Roberts et al 2019 reference [#372](https://github.com/CICE-Consortium/Icepack/pull/372)

## 

