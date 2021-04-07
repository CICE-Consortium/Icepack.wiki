# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  7 April 2021

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/Icepack/releases): Icepack v1.2.4  (Dec 18, 2020)

## 

**Bug fixes:**
- Initialization of salinity in zsalinity parameterization [#346](https://github.com/CICE-Consortium/Icepack/pull/346)

**Enhancements:**
- Move shortwave absorbed in negligible snow layers to surface. [#355](https://github.com/CICE-Consortium/Icepack/pull/355) 
- Add abort in ITD for rare case where (hicen_init(n+1) - hicen_init(n)) <= 0) [#337](https://github.com/CICE-Consortium/Icepack/pull/337) 
- Modify error tolerance for rare mush thermo failure. [#352](https://github.com/CICE-Consortium/Icepack/pull/352)
- Adjust emissivity to 0.985, set default NBGCLYR=1. [#348](https://github.com/CICE-Consortium/Icepack/pull/348)
- Add test for zsalinity parameterization [#344](https://github.com/CICE-Consortium/Icepack/pull/344)
- Add automated Github Actions testing on Pull Requests and Pushes to master and releases [#347](https://github.com/CICE-Consortium/Icepack/pull/347), Update Github Actions script [#359](https://github.com/CICE-Consortium/Icepack/pull/359)
- Update color references in test results script [#359](https://github.com/CICE-Consortium/Icepack/pull/359) 
- Update conda macos implementation [#359](https://github.com/CICE-Consortium/Icepack/pull/359) 
- Port to Compy [#353](https://github.com/CICE-Consortium/Icepack/pull/353), [#356](https://github.com/CICE-Consortium/Icepack/pull/356)

**Documentation:**
- Update revision number and fix error in one reference [#358](https://github.com/CICE-Consortium/Icepack/pull/358)  
- Update documentation on addition diagnostic output. [#331](https://github.com/CICE-Consortium/Icepack/pull/331) 
- Update readthedocs requirements for bibtex [#345](https://github.com/CICE-Consortium/Icepack/pull/345)
- Update copyright year [#349](https://github.com/CICE-Consortium/Icepack/pull/349)  [#350](https://github.com/CICE-Consortium/Icepack/pull/350) 