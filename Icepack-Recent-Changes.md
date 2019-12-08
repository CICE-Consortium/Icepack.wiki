# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  7 December 2019

By:  E. Hunke

[Last numbered release](https://github.com/CICE-Consortium/Icepack/releases): Icepack v1.1.2  (Oct 16, 2019)

## 

**Major changes:**

* Add the joint thickness and floe size distribution (FSD) of L. Roach and colleagues.  This introduces a non backwards compatible change to icepack_step_therm1 due to a new argument, fside. [#281](https://github.com/CICE-Consortium/Icepack/pull/281) [#286](https://github.com/CICE-Consortium/Icepack/pull/286) [#288](https://github.com/CICE-Consortium/Icepack/pull/288)

**Enhancements:**

* Update Icepack interface calls to use keywords in the Icepack driver [#282](https://github.com/CICE-Consortium/Icepack/pull/282)
* Technical updates and interface refactoring [#285](https://github.com/CICE-Consortium/Icepack/pull/285)
  * Rename interfaces in icepack_mushy_physics, these routines were also added to icepack_intfc and made public
     * temperature_mush->icepack_mushy_temperature_mush 
     * liquid_fraction->icepack_mushy_liquid_fraction
     * density_brine->icepack_mushy_density_brine
  * Rename two interfaces in icepack_zbgc to clarify the name  (not backwards compatible)
     * icepack_init_ocean_conc->icepack_init_ocean_bio
     * icepack_init_OceanConcArray->icepack_load_ocean_bio_array
  * Introduce default initialization for tracer indices and flags
  * Modify icepack_step_therm2 interface  (not backwards compatible)
     * Remove n_aero argument to move toward use of internal value
  * Modify icepack_step_radiation interface (not backwards compatible)
     * Remove several tracer flags and indices to move toward use of internal value
     * Split large tracer array and instead pass specific individual tracer arrays 
     * Rename argumetn zbion to trcrn_bgcsw
  * Modified several routines in icepack_shortwave.F90 to leverage internal values of tracer flags and indices
  * Add ability to set ncat, nilyr, nslyr, nblyr, and nfsd via icepack tracer indices init and query methods
  * Fix error in NBGCLYR value in icepack bgcsklNice test (not bit-for-bit)
* Enhance interface documentation [#284](https://github.com/CICE-Consortium/Icepack/pull/284)
* Update documentation [#285](https://github.com/CICE-Consortium/Icepack/pull/285)
* Improve automation of test reporting and Zenodo links [#278](https://github.com/CICE-Consortium/Icepack/pull/278)

**Bug fixes:**

* None