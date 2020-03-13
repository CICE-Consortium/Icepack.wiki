# Important changes to the code on the master branch since the last numbered release
 
## 

Date of last update:  13 March 2020

By:  T. Craig

[Last numbered release](https://github.com/CICE-Consortium/Icepack/releases): Icepack v1.2.0  (Dec 9, 2019)

## 

**Major changes:**

**Bug fixes:**
* Update to wave fracture including bug fix [#299](https://github.com/CICE-Consortium/Icepack/pull/299), changes answers for fsd12 cases
* Update wavespec convergence algorithm to fix bug, reduce memory, and improve performance in the random option implementation, [#305](https://github.com/CICE-Consortium/Icepack/pull/305)
* Change order of operations in albedo calculation for restart consistency [#303](https://github.com/CICE-Consortium/Icepack/pull/303), does not change answers in standard test cases

**Enhancements:**
* Add adaptive timestepping for FSD lateral melt and growth [#298](https://github.com/CICE-Consortium/Icepack/pull/298)
* Update machines/compilers for izumi [#295](https://github.com/CICE-Consortium/Icepack/pull/295), for cori [#304](https://github.com/CICE-Consortium/Icepack/pull/304)
* Add laptop/linux capability via conda [#296](https://github.com/CICE-Consortium/Icepack/pull/296)
* Fix nt_zbgc_frac and n_aero initialization in icepack driver [#300](https://github.com/CICE-Consortium/Icepack/pull/300) [#302](https://github.com/CICE-Consortium/Icepack/pull/302)

**Documentation:**
* Add html anchors when reporting results [#290](https://github.com/CICE-Consortium/Icepack/pull/290)
* Update community bulletin board/forum links [#291](https://github.com/CICE-Consortium/Icepack/pull/291)
* Add information for contributing [#293](https://github.com/CICE-Consortium/Icepack/pull/293)
* Update documentation [#292](https://github.com/CICE-Consortium/Icepack/pull/292), [#305](https://github.com/CICE-Consortium/Icepack/pull/305)
* Update copyright and internal version number [#301](https://github.com/CICE-Consortium/Icepack/pull/301)

