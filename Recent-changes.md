# Important changes to the code since the last numbered release

     Date of last update:  12 Feb 2018
     By:  E. Hunke
     Last numbered version:  CICE v5.1.2  

CICE was refactored to separate the column physics code from the rest of the model.  The column physics is now the core of Icepack, and a driver and testing scripts have been implemented.

Additional enhancements:
- Full vertical biogeochemistry code, including particulate iron, humic material, modal aerosols, proteins, stationary and mobile phases
- Biogeochemistry can now feed back on sea ice physics through the shortwave formulation
- The ice velocity can optionally be included in the calculation of wind stress
- A warning package captures diagnostic and error information from within the column physics, for printing by the driver

Bug fixes:
- limit exponential arguments to avoid underflows in shortwave, mechanical redistribution, brine height (PR #127 #132 #158 #169)
- Use vvel instead of uvel for y-component of atmosphere-ice stress with high-frequency option (PR #142)
- Use net shortwave sum instead of cosine of the zenith angle to limit shortwave calculation for low-/no-light conditions
- Correct roundoff errors in the delta-Eddington shortwave calculation
- Define interface temperature in the brine height parameterization
- Provide flexibility for tracking frazil ice salt/water in the ice or ocean model component
- When ponds are very thin, ignore them in the radiation calculation
- Ensure fractions of snow, ponds and bare ice sum to 1
- Wrap pond tracers in conditional blocks in mushy thermodynamics and form drag parameterization
- Miscellaneous bug fixes for biogeochemistry and brine height tracer (hbrine)

[Previous numbered release](https://github.com/CICE-Consortium/CICE-svn-trunk/releases) 