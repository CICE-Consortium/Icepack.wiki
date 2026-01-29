# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  28 Jan 2026

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/Icepack/releases): Icepack v1.5.2  (Aug 29, 2025)


**Major Changes**
* [#543](https://github.com/CICE-Consortium/Icepack/pull/543) Update residual ice zapping, add namelist to control thresholds. **THIS CHANGES ANSWERS**

**Bug fixes**

* [#552](https://github.com/CICE-Consortium/Icepack/pull/552) Enforce minimum snow grain radius **THIS CHANGES ANSWERS for snow and bgc configurations**
* [#542](https://github.com/CICE-Consortium/Icepack/pull/542) Update Tsnice computation, changes history output for f_sitempsnic.

**Enhancements**

* [#545](https://github.com/CICE-Consortium/Icepack/pull/545) Add option for externally generated significant wave height.  **Some of the Icepack interfaces have been updated, this is not backwards compatible for calls to subroutine icepack_step_wavefracture and may not be backwards compatible for calls to icepack_step_therm2**
* [#541](https://github.com/CICE-Consortium/Icepack/pull/541) Update automated check for job completion for test suites 
* [#539](https://github.com/CICE-Consortium/Icepack/pull/539) Removed some unused code, updated information about conda installation on Mac.

**Documentation**
* [#549](https://github.com/CICE-Consortium/Icepack/pull/549) Update and clarify uv and par radiation descriptions in code comments and documentation
* [#547](https://github.com/CICE-Consortium/Icepack/pull/547) Fix typo in documentation

**Summary of Icepack interface changes**
* icepack_parameters
  * Add weight_height_type (optional)
  * Add itd_area_min, itd_mass_min (optional)
* icepack_step_therm2
  * Remove dwavefreq (was optional)
* icepack_step_wavefrac
  * Remove wave_spec_type (redundant, set in icepack_parameters)
  * Add wave_height (optional)
## 

