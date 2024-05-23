This sample output allows users to verify their port.  These results are created from Icepack1.4.1 by running

```
./icepack.setup -m conda -e macos --case basecase -s diag1,run1year
cd basecase
./icepack.build
./icepack.submit
conda activate icepack
../configuration/scripts/tests/timeseries.csh logs/ice_diag.full_ITD.*
```

The standalone Icepack runs 4 different columns (full_ITD, icefree, land, and slab) by default.  Each column uses the same namelist and forcing but different lon/lat locations and different initial conditions.  The log files and "full-ITD" plots from this run are attached below.

[icepack.bldlog.240523-093212](https://github.com/CICE-Consortium/Icepack/files/15420324/icepack.bldlog.240523-093212.txt)<br>
[icepack.runlog.240523-093420](https://github.com/CICE-Consortium/Icepack/files/15420337/icepack.runlog.240523-093420.txt)<br>
[ice_diag.full_ITD.240523-093420](https://github.com/CICE-Consortium/Icepack/files/15420278/ice_diag.full_ITD.240523-093420.txt)<br>
[ice_diag.icefree.240523-093420](https://github.com/CICE-Consortium/Icepack/files/15420327/ice_diag.icefree.240523-093420.txt)<br>
[ice_diag.land.240523-093420](https://github.com/CICE-Consortium/Icepack/files/15420329/ice_diag.land.240523-093420.txt)<br>
[ice_diag.slab.240523-093420](https://github.com/CICE-Consortium/Icepack/files/15420331/ice_diag.slab.240523-093420.txt)<br>

![ice_diag full_ITD 240523-093420_air_temperature](https://github.com/CICE-Consortium/Icepack/assets/8182814/5e00194f-7411-4d33-bb1a-650868cde3eb)
![ice_diag full_ITD 240523-093420_area_fraction](https://github.com/CICE-Consortium/Icepack/assets/8182814/4e7201b9-c85a-474b-b26e-b8e779401fbf)
![ice_diag full_ITD 240523-093420_avg_ice_thickness](https://github.com/CICE-Consortium/Icepack/assets/8182814/5ef25778-32c3-4a9f-8a51-d3e75a6ab232)
![ice_diag full_ITD 240523-093420_avg_salinity](https://github.com/CICE-Consortium/Icepack/assets/8182814/054ba273-5509-448d-94bd-f7707e78c765)
![ice_diag full_ITD 240523-093420_avg_snow_depth](https://github.com/CICE-Consortium/Icepack/assets/8182814/1121cc34-46eb-43ed-8cf8-c6a2e60bc282)
![ice_diag full_ITD 240523-093420_bottom_melt](https://github.com/CICE-Consortium/Icepack/assets/8182814/09e4ba29-df5a-4cc8-a747-83cf3f993e5a)
![ice_diag full_ITD 240523-093420_congelation](https://github.com/CICE-Consortium/Icepack/assets/8182814/2f522984-1833-4d9d-99e7-b426bff93e3f)
![ice_diag full_ITD 240523-093420_intnl_enrgy_chng](https://github.com/CICE-Consortium/Icepack/assets/8182814/338bad22-6ab5-435f-b41c-398504b58f9f)
![ice_diag full_ITD 240523-093420_latent_heat_flx](https://github.com/CICE-Consortium/Icepack/assets/8182814/f0ca6e8f-e07a-47a3-98ea-1d6dff11b5b6)
![ice_diag full_ITD 240523-093420_lateral_melt](https://github.com/CICE-Consortium/Icepack/assets/8182814/f304ccab-4120-4491-8581-17f0049e7d55)
![ice_diag full_ITD 240523-093420_longwave_radiation](https://github.com/CICE-Consortium/Icepack/assets/8182814/53eee0dd-5f24-4917-8220-813775b30978)
![ice_diag full_ITD 240523-093420_new_ice](https://github.com/CICE-Consortium/Icepack/assets/8182814/2c55011e-5516-4f3e-a2d7-936cfd9d3f6f)
![ice_diag full_ITD 240523-093420_outward_longwave_flx](https://github.com/CICE-Consortium/Icepack/assets/8182814/16673b13-09cb-4ca4-9875-304034eabe90)
![ice_diag full_ITD 240523-093420_sensible_heat_flx](https://github.com/CICE-Consortium/Icepack/assets/8182814/a8353dc7-d793-4966-beb4-dc621d5e31c9)
![ice_diag full_ITD 240523-093420_shortwave_radiation_sum](https://github.com/CICE-Consortium/Icepack/assets/8182814/9844fe6c-9591-4fca-8e85-4975b653a9a1)
![ice_diag full_ITD 240523-093420_snowfall](https://github.com/CICE-Consortium/Icepack/assets/8182814/46e4b74a-f912-4475-8ab0-6d3bbe91eb29)
![ice_diag full_ITD 240523-093420_surface_temperature](https://github.com/CICE-Consortium/Icepack/assets/8182814/5792ec5c-c5de-4c14-b6e4-9471679b56d9)
![ice_diag full_ITD 240523-093420_top_melt](https://github.com/CICE-Consortium/Icepack/assets/8182814/9ac56975-892b-46c6-8df7-72110cdbc5bb)
