This sample output allows users to verify their port.  These results are created from Icepack1.3.4 by running

```
./icepack.setup -m conda -e macos --case basecase -s diag1,run1year
cd basecase
./icepack.build
./icepack.submit
conda activate icepack
../configuration/scripts/tests/timeseries.csh logs/ice_diag.full_ITD.*
```

The standalone Icepack runs 4 different columns (full_ITD, icefree, land, and slab) by default.  Each column uses the same namelist and forcing but different lon/lat locations and different initial conditions.  The log files and "full-ITD" plots from this run are attached below.

[icepack.bldlog.240523-125203](https://github.com/CICE-Consortium/Icepack/files/15422359/icepack.bldlog.240523-125203.txt)<br>
[icepack.runlog.240523-125244](https://github.com/CICE-Consortium/Icepack/files/15422360/icepack.runlog.240523-125244.txt)<br>
[ice_diag.full_ITD.240523-125244](https://github.com/CICE-Consortium/Icepack/files/15422364/ice_diag.full_ITD.240523-125244.txt)<br>
[ice_diag.land.240523-125244](https://github.com/CICE-Consortium/Icepack/files/15422367/ice_diag.land.240523-125244.txt)<br>
[ice_diag.icefree.240523-125244](https://github.com/CICE-Consortium/Icepack/files/15422365/ice_diag.icefree.240523-125244.txt)<br>
[ice_diag.slab.240523-125244](https://github.com/CICE-Consortium/Icepack/files/15422371/ice_diag.slab.240523-125244.txt)<br>


![ice_diag full_ITD 240523-125244_area_fraction](https://github.com/CICE-Consortium/Icepack/assets/8182814/750daf1d-bef4-4ae7-9474-68df44aaf600)
![ice_diag full_ITD 240523-125244_avg_ice_thickness](https://github.com/CICE-Consortium/Icepack/assets/8182814/239d848b-cc2a-45a0-a563-5e697fd11caa)
![ice_diag full_ITD 240523-125244_avg_snow_depth](https://github.com/CICE-Consortium/Icepack/assets/8182814/bd3a226e-c71a-45b3-a247-4a116c0addc8)
![ice_diag full_ITD 240523-125244_air_temperature](https://github.com/CICE-Consortium/Icepack/assets/8182814/7d2fdf51-8d9f-4496-b824-42bbb53eeaaf)
![ice_diag full_ITD 240523-125244_shortwave_radiation_sum](https://github.com/CICE-Consortium/Icepack/assets/8182814/2c1cdd95-957e-4403-a331-dd201c06758a)
![ice_diag full_ITD 240523-125244_longwave_radiation](https://github.com/CICE-Consortium/Icepack/assets/8182814/d71dcadd-6231-41e3-97b5-011c6d86a0a6)
![ice_diag full_ITD 240523-125244_snowfall](https://github.com/CICE-Consortium/Icepack/assets/8182814/a476dc6a-8ad7-41d1-b95a-3a33f524e0d4)
![ice_diag full_ITD 240523-125244_avg_salinity](https://github.com/CICE-Consortium/Icepack/assets/8182814/953b84c5-1991-4567-b7fc-61575c49e150)
![ice_diag full_ITD 240523-125244_surface_temperature](https://github.com/CICE-Consortium/Icepack/assets/8182814/2508ca88-8d8e-4ff0-81df-ff1e90c2ff3a)
![ice_diag full_ITD 240523-125244_outward_longwave_flx](https://github.com/CICE-Consortium/Icepack/assets/8182814/46dff381-db7c-43a7-8e5c-88c9668c8344)
![ice_diag full_ITD 240523-125244_sensible_heat_flx](https://github.com/CICE-Consortium/Icepack/assets/8182814/0b5a423a-fbdf-4f64-a182-6c007b3fd2f9)
![ice_diag full_ITD 240523-125244_latent_heat_flx](https://github.com/CICE-Consortium/Icepack/assets/8182814/07d8ef48-70c3-4562-8d97-e64f3c7a94e4)
![ice_diag full_ITD 240523-125244_top_melt](https://github.com/CICE-Consortium/Icepack/assets/8182814/cccf67db-5298-4648-a494-b3c649b6c288)
![ice_diag full_ITD 240523-125244_bottom_melt](https://github.com/CICE-Consortium/Icepack/assets/8182814/5b5c6f43-41ca-4304-8080-52e67f55b5cb)
![ice_diag full_ITD 240523-125244_lateral_melt](https://github.com/CICE-Consortium/Icepack/assets/8182814/f1a7d2dc-2bde-4406-a7da-068becae3f9f)
![ice_diag full_ITD 240523-125244_new_ice](https://github.com/CICE-Consortium/Icepack/assets/8182814/c40fd795-2fd7-404e-bbcd-f06523ec7f98)
![ice_diag full_ITD 240523-125244_congelation](https://github.com/CICE-Consortium/Icepack/assets/8182814/2998dd0b-4ed2-4a87-94f9-629e6fd71b36)
![ice_diag full_ITD 240523-125244_intnl_enrgy_chng](https://github.com/CICE-Consortium/Icepack/assets/8182814/b4d2c114-e81c-4540-a3b9-e731879ebd5e)
