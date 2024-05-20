# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  20 May 2024

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/Icepack/releases): Icepack v1.4.0  (Oct 30, 2023)


**Major Changes**

**Bug fixes**

- BL99 thermodyanics fixes.  Correct ks units in dEdd code.  Update enthalpy calculation when temperature is adjusted,  **Could change answers for BL99 thermodynamics**.  [#476](https://github.com/CICE-Consortium/Icepack/pull/476)

**Enhancements**

- Update usage of optional argument wlat in lateral_melt in icepack_therm_itd.F90.  [#477](https://github.com/CICE-Consortium/Icepack/pull/477)
- Update conda macos debug flags to avoid compiler issue with -ffpe-trap=invalid.  [#484](https://github.com/CICE-Consortium/Icepack/pull/484)
- Add gnuplot to the conda environment [#483](https://github.com/CICE-Consortium/Icepack/pull/483)

**Documentation**

- Update Pull Request template to ask for additional information about PR.  [#484](https://github.com/CICE-Consortium/Icepack/pull/484)
- Add tutorial to User Guide as an Appendix. [#485](https://github.com/CICE-Consortium/Icepack/pull/485)
- Update version and copyright.  [#486](https://github.com/CICE-Consortium/Icepack/pull/486), [#487](https://github.com/CICE-Consortium/Icepack/pull/487)

## 

