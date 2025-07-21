# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  21 July 2025

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/Icepack/releases): Icepack v1.5.0  (Nov 19, 2024)


**Major Changes**

* [#500](https://github.com/CICE-Consortium/Icepack/pull/500) Add MDF/Mosaic forcing options.  Add several new icepack namelist including hi_init_slab, hsno_init_slab, hbar_init_itd, hsno_init_itd, sst_init, sss_fixed, qdp_fixed, hmix_fixed, and precalc_forc.  Several migrate model defaults to namelist while precalc_forc modifies the forcing methods.
* [#515](https://github.com/CICE-Consortium/Icepack/pull/515), [#530](https://github.com/CICE-Consortium/Icepack/pull/530) Add a new, sea-level pond scheme

**Bug fixes**

* [#504](https://github.com/CICE-Consortium/Icepack/pull/504) Use freshwater density for ponds and correct pond area fractions. **Changes answers for mushy physics with level-ice or topo melt ponds.**
* [#513](https://github.com/CICE-Consortium/Icepack/pull/513) Fix set_sfcflux argument order, which caused errors for models using calc_tsfc=.false.
* [#519](https://github.com/CICE-Consortium/Icepack/pull/519) Fix negative silicate in ice BGC.

**Enhancements**

* [#509](https://github.com/CICE-Consortium/Icepack/pull/509) Update Permutter port 
* [#510](https://github.com/CICE-Consortium/Icepack/pull/510) Update derecho gnu, add code coverage capability via lcov
* [#521](https://github.com/CICE-Consortium/Icepack/pull/521) Complete deprecation of zsalinity
* [#523](https://github.com/CICE-Consortium/Icepack/pull/523) Update set_version_number.csh to include automatic updates to the zenodo file, .zenodo.json.
* [#518](https://github.com/CICE-Consortium/Icepack/pull/518) [#526](https://github.com/CICE-Consortium/Icepack/pull/526) Add a semi-implicit thermodynamic coupling option, enforce mass and energy conservation for sublimation and deposition, and enable photosynthetic radiation, as needed for the GEOS model.
* [#529](https://github.com/CICE-Consortium/Icepack/pull/529) Move snow metamorphosis tuning parameters to namelist

**Documentation**

* [#514](https://github.com/CICE-Consortium/Icepack/pull/514), [#522](https://github.com/CICE-Consortium/Icepack/pull/522), [#524](https://github.com/CICE-Consortium/Icepack/pull/524) Update Copyright, Distribution Policy, and License
* [#524](https://github.com/CICE-Consortium/Icepack/pull/524) Update version to Icepack1.5.1
* [#525](https://github.com/CICE-Consortium/Icepack/pull/525) Rename attribute in history output for proleptic gregorian calendars
* [#531](https://github.com/CICE-Consortium/Icepack/pull/531) Update zenodo author list

## 

