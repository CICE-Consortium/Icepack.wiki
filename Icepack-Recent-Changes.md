# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  11 Dec 2020

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/Icepack/releases): Icepack v1.2.3  (Aug 27, 2020)

## 

**Major changes:**

**Bug fixes:**

- Remove duplicate definition of floeshape and set it to 0.66.  Prior versions had it set to 0.666 in fsd and 0.66 outside fsd.  **This changes answers but only affect the results of the fsd cases**.  [#342](https://github.com/CICE-Consortium/Icepack/pull/342)
- Fix bug in atmo_boundary_layer in the iteration of Z/L, ustar, tstar, and qstar.  **This may change results slightly** and does so in some of the test cases.  This fixes the convergence check.  [#341](https://github.com/CICE-Consortium/Icepack/pull/341)

**Enhancements:**

- Move sw_redist, sw_frac, sw_dtemp from the thermo namelist to the shortwave namelist in the icepack driver.  **This could cause some problems for old icepack namelist files.** [#343](https://github.com/CICE-Consortium/Icepack/pull/343)
- Add hfrazilmin and floediam variables to icepack_parameter settings and to the icepack driver.  [#342](https://github.com/CICE-Consortium/Icepack/pull/342)

**Documentation:**

- Fix ice strength documentation [#336](https://github.com/CICE-Consortium/Icepack/pull/336)
- Fix journal reference [#339](https://github.com/CICE-Consortium/Icepack/pull/339)
