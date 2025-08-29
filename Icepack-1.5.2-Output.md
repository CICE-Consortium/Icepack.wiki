This sample output allows users to verify their port.  These results are created from Icepack1.5.2 by running

```
./icepack.setup -m conda -e macos --case basecase -s diag1,run1year
cd basecase
./icepack.build
./icepack.submit
conda activate icepack
../configuration/scripts/tests/timeseries.csh logs/ice_diag.full_ITD.*
```

The standalone Icepack runs 4 different columns (full_ITD, icefree, land, and slab) by default.  Each column uses the same namelist and forcing but different lon/lat locations and different initial conditions.  The log files and "full-ITD" plots from this run are attached below.

[icepack.bldlog.250829-025744.txt](https://github.com/user-attachments/files/22043548/icepack.bldlog.250829-025744.txt)
[icepack.runlog.250829-025829.txt](https://github.com/user-attachments/files/22043549/icepack.runlog.250829-025829.txt)
[ice_diag.full_ITD.250829-025829.txt](https://github.com/user-attachments/files/22043556/ice_diag.full_ITD.250829-025829.txt)
[ice_diag.icefree.250829-025829.txt](https://github.com/user-attachments/files/22043560/ice_diag.icefree.250829-025829.txt)
[ice_diag.land.250829-025829.txt](https://github.com/user-attachments/files/22043562/ice_diag.land.250829-025829.txt)
[ice_diag.slab.250829-025829.txt](https://github.com/user-attachments/files/22043566/ice_diag.slab.250829-025829.txt)
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_area_fraction" src="https://github.com/user-attachments/assets/ebf722c7-a67f-4320-8b93-628a8a70619d" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_avg_ice_thickness" src="https://github.com/user-attachments/assets/34ac56ab-3579-4e6e-8438-9b132368f420" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_avg_snow_depth" src="https://github.com/user-attachments/assets/51e56e56-4d09-47cd-a555-8d2604d90708" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_air_temperature" src="https://github.com/user-attachments/assets/f252fed0-e9e0-40b8-97b6-5b70d8a8670d" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_shortwave_radiation_sum" src="https://github.com/user-attachments/assets/765b59a9-c051-4bf4-a8aa-db854e384392" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_longwave_radiation" src="https://github.com/user-attachments/assets/6c14379d-db16-4eb1-acd9-d08cd1c8b79c" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_snowfall" src="https://github.com/user-attachments/assets/291af933-574c-4167-ab8c-7013cff1ff48" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_avg_salinity" src="https://github.com/user-attachments/assets/7fd2c634-6f6e-4d12-bc66-089d2950ce9c" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_surface_temperature" src="https://github.com/user-attachments/assets/983d9567-97a7-49c3-8b07-61b857ad8512" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_outward_longwave_flx" src="https://github.com/user-attachments/assets/ca197b26-6f95-4eb3-9f3b-4283b1e6496a" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_sensible_heat_flx" src="https://github.com/user-attachments/assets/13780d72-d493-4179-9b7c-51c79cb0fedf" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_latent_heat_flx" src="https://github.com/user-attachments/assets/9d2c7cd5-c9cd-4cdc-8c61-0b70a20a287e" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_top_melt" src="https://github.com/user-attachments/assets/c8e6a536-67cc-40b9-afc7-02761082e0f2" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_bottom_melt" src="https://github.com/user-attachments/assets/ec53c161-7dd2-42cb-ad2e-6b35d5e80a08" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_lateral_melt" src="https://github.com/user-attachments/assets/8710d3a6-0de0-425e-89e0-3c23721b3f6e" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_new_ice" src="https://github.com/user-attachments/assets/893d4a51-1fd7-4528-870b-b6662f25c104" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_congelation" src="https://github.com/user-attachments/assets/3dbde8ae-49c9-4e6b-bf64-217093f0308b" />
<img width="1920" height="960" alt="ice_diag full_ITD 250829-025829_intnl_enrgy_chng" src="https://github.com/user-attachments/assets/f7f5c8db-85cd-4081-aa49-b89b74d070c1" />
