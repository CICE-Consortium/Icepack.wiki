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

![ice_diag full_ITD 240523-093420_area_fraction](https://github.com/CICE-Consortium/Icepack/assets/8182814/431529ad-e9b6-4abb-b7d3-0a75b9f9a7f8)
![ice_diag full_ITD 240523-093420_avg_ice_thickness](https://github.com/CICE-Consortium/Icepack/assets/8182814/45047134-05c1-4e60-a64b-3b2c9d1206b2)
![ice_diag full_ITD 240523-093420_avg_snow_depth](https://github.com/CICE-Consortium/Icepack/assets/8182814/583294b9-8aca-42b5-8a97-d468a25c80cb)
![ice_diag full_ITD 240523-093420_air_temperature](https://github.com/CICE-Consortium/Icepack/assets/8182814/0df32c43-3695-4023-81db-5a425f2eb4e3)
![ice_diag full_ITD 240523-093420_shortwave_radiation_sum](https://github.com/CICE-Consortium/Icepack/assets/8182814/ab3a9418-95ec-41d9-b7a1-93a83ce1b9c3)
![ice_diag full_ITD 240523-093420_longwave_radiation](https://github.com/CICE-Consortium/Icepack/assets/8182814/75b006ff-98a8-45d8-abae-07aff04e037c)
![ice_diag full_ITD 240523-093420_snowfall](https://github.com/CICE-Consortium/Icepack/assets/8182814/55afca7b-eb6a-496e-b8e8-555b1703e885)
![ice_diag full_ITD 240523-093420_avg_salinity](https://github.com/CICE-Consortium/Icepack/assets/8182814/29d44d42-6aca-46d3-a3a8-395d6923e5a0)
![ice_diag full_ITD 240523-093420_surface_temperature](https://github.com/CICE-Consortium/Icepack/assets/8182814/d2760315-7e89-45de-9e39-7973090bf277)
![ice_diag full_ITD 240523-093420_outward_longwave_flx](https://github.com/CICE-Consortium/Icepack/assets/8182814/e177f4da-8120-4c57-b6b0-fe63daecad9f)
![ice_diag full_ITD 240523-093420_sensible_heat_flx](https://github.com/CICE-Consortium/Icepack/assets/8182814/57ad72eb-bf0f-4c20-add5-5f21dc2623b9)
![ice_diag full_ITD 240523-093420_latent_heat_flx](https://github.com/CICE-Consortium/Icepack/assets/8182814/6eba8e58-de0c-4e6a-a44e-bf45627975a7)
![ice_diag full_ITD 240523-093420_top_melt](https://github.com/CICE-Consortium/Icepack/assets/8182814/1037b7a3-0b42-437f-b641-204c1ee9c4b9)
![ice_diag full_ITD 240523-093420_bottom_melt](https://github.com/CICE-Consortium/Icepack/assets/8182814/50971e2d-6d18-48a6-bb6f-31bff79df644)
![ice_diag full_ITD 240523-093420_lateral_melt](https://github.com/CICE-Consortium/Icepack/assets/8182814/e6abd46a-6d43-40f8-9500-a1271da4e548)
![ice_diag full_ITD 240523-093420_new_ice](https://github.com/CICE-Consortium/Icepack/assets/8182814/6243ad6b-65d9-4fa5-bee4-862e6f797a91)
![ice_diag full_ITD 240523-093420_congelation](https://github.com/CICE-Consortium/Icepack/assets/8182814/dcb6b247-c2dd-4aa4-b9ce-5c3a03c6ec37)
![ice_diag full_ITD 240523-093420_intnl_enrgy_chng](https://github.com/CICE-Consortium/Icepack/assets/8182814/ee362a60-e760-48fe-b4f2-38ce0bf2f0f3)
