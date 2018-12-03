# Important changes to the code on the master branch since the last numbered release

     Date of last update:  3 Dec 2018
     By:  E. Hunke
     Last numbered version:  Icepack v1.0.2  

Enhancements:
- Additional machine support [#181](https://github.com/CICE-Consortium/Icepack/pull/181) [#206](https://github.com/CICE-Consortium/Icepack/pull/206) [#210](https://github.com/CICE-Consortium/Icepack/pull/210) [#240](https://github.com/CICE-Consortium/Icepack/pull/240)
- Change statement functions to Fortran standard functions [#181](https://github.com/CICE-Consortium/Icepack/pull/181)
- Improved code coverage with extended tests [#196](https://github.com/CICE-Consortium/Icepack/pull/196)
- Make automated testing easier [#207](https://github.com/CICE-Consortium/Icepack/pull/207)
- Support coupling in RASM [#208](https://github.com/CICE-Consortium/Icepack/pull/208) [#232](https://github.com/CICE-Consortium/Icepack/pull/232)
- Reordered ice_in [#210](https://github.com/CICE-Consortium/Icepack/pull/210)
- Improved warning system [#212](https://github.com/CICE-Consortium/Icepack/pull/212) [#234](https://github.com/CICE-Consortium/Icepack/pull/234)
- Move emissivity into namelist [#213](https://github.com/CICE-Consortium/Icepack/pull/213)
- Improve initialization for use in CICE [#216](https://github.com/CICE-Consortium/Icepack/pull/216)
- Add CMIP6 support [#219](https://github.com/CICE-Consortium/Icepack/pull/219) was reverted in [#224](https://github.com/CICE-Consortium/Icepack/pull/224) and replaced with [#225](https://github.com/CICE-Consortium/Icepack/pull/225)
- Add namelist option to dump restart information at the end of the run [#221](https://github.com/CICE-Consortium/Icepack/pull/221)
- Update documentation and license

Bug fixes:
- Ensure that the runlogs are correctly found if a build fails on Travis [#173](https://github.com/CICE-Consortium/Icepack/pull/173)
- Add quotes to fix icepack.setup script problem on Mac OS X [#175](https://github.com/CICE-Consortium/Icepack/pull/175)
- Have the driver read the grid namelist [#196](https://github.com/CICE-Consortium/Icepack/pull/196)
- Correct biogeochemistry tests [#199](https://github.com/CICE-Consortium/Icepack/pull/199) [#203](https://github.com/CICE-Consortium/Icepack/pull/203)
- Fix restart failures associated with SST restoring [#201](https://github.com/CICE-Consortium/Icepack/pull/201)
- Remove faulty logic in atmo [#196](https://github.com/CICE-Consortium/Icepack/pull/196)
- Fix time level inconsistency in transport [#222](https://github.com/CICE-Consortium/Icepack/pull/222) (changes answers)
- Fix intent(inout) in shortwave_dEdd_set_snow [#227](https://github.com/CICE-Consortium/Icepack/pull/227) (changes answers)
- Do not reinitialize parameters to 0 on subsequent parameter initialization calls [#230](https://github.com/CICE-Consortium/Icepack/pull/230)

[Previous numbered release](https://github.com/CICE-Consortium/Icepack/releases) 