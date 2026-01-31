This sample output allows users to verify their port.  These results are created from Icepack1.5.3 by running

```
./icepack.setup -m conda -e macos --case basecase -s diag1,run1year
cd basecase
./icepack.build
./icepack.submit
conda activate icepack
../configuration/scripts/tests/timeseries.csh logs/ice_diag.full_ITD.*
```

The standalone Icepack runs 4 different columns (full_ITD, icefree, land, and slab) by default.  Each column uses the same namelist and forcing but different lon/lat locations and different initial conditions.  The log files and "full-ITD" plots from this run are attached below.

[icepack.runlog.260128-133338.txt](https://github.com/user-attachments/files/24986379/icepack.runlog.260128-133338.txt)
[icepack.bldlog.260128-133016.txt](https://github.com/user-attachments/files/24986381/icepack.bldlog.260128-133016.txt)
[ice_diag.full_ITD.260128-133338.txt](https://github.com/user-attachments/files/24986401/ice_diag.full_ITD.260128-133338.txt)
[ice_diag.icefree.260128-133338.txt](https://github.com/user-attachments/files/24986452/ice_diag.icefree.260128-133338.txt)
[ice_diag.land.260128-133338.txt](https://github.com/user-attachments/files/24986453/ice_diag.land.260128-133338.txt)
[ice_diag.slab.260128-133338.txt](https://github.com/user-attachments/files/24986455/ice_diag.slab.260128-133338.txt)
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_area_fraction" src="https://github.com/user-attachments/assets/fd96f7e0-b3ae-4d82-88fd-d414f36ab9c2" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_avg_ice_thickness" src="https://github.com/user-attachments/assets/4057da5b-407f-46bd-a646-4b2e82b28f7f" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_avg_snow_depth" src="https://github.com/user-attachments/assets/a4448c8c-94d5-4a2b-9b19-b409a9174123" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_air_temperature" src="https://github.com/user-attachments/assets/1ca4e2bc-25b3-4f6f-a88a-4718c43ba2ca" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_shortwave_radiation_sum" src="https://github.com/user-attachments/assets/ed1fc043-69ec-49bd-bdeb-4b3896f6d17a" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_longwave_radiation" src="https://github.com/user-attachments/assets/73c6834b-dfb4-44de-931c-4e1e5c5de84c" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_snowfall" src="https://github.com/user-attachments/assets/509e2fcb-729c-434e-bcd2-e77a2afc7326" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_avg_salinity" src="https://github.com/user-attachments/assets/64c36071-d6e7-41b7-8a1a-cd3726067ce4" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_surface_temperature" src="https://github.com/user-attachments/assets/18598032-9711-424c-9d5a-584ac81cd23d" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_outward_longwave_flx" src="https://github.com/user-attachments/assets/a235ee9f-0d93-4617-8dc4-b3ca60c53170" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_sensible_heat_flx" src="https://github.com/user-attachments/assets/f8928b15-3967-4888-8c63-71d4a08621c1" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_latent_heat_flx" src="https://github.com/user-attachments/assets/83d9a294-9019-4266-a61e-a21a755e235f" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_top_melt" src="https://github.com/user-attachments/assets/c8a400ff-b5a9-43de-b232-b89c1d94babc" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_bottom_melt" src="https://github.com/user-attachments/assets/6b3b2cc9-8460-4f0d-aaa3-5eedfebe2b5c" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_lateral_melt" src="https://github.com/user-attachments/assets/dcced10b-5f28-465a-b36b-195829cd5d03" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_new_ice" src="https://github.com/user-attachments/assets/9270f510-6c6a-47f5-ac33-c50892412d9c" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_congelation" src="https://github.com/user-attachments/assets/8b6913f0-2e68-47c8-bdd8-1ef777020b4a" />
<img width="1920" height="960" alt="ice_diag full_ITD 260128-133338_intnl_enrgy_chng" src="https://github.com/user-attachments/assets/bcd19f99-f128-4d45-8128-8c4b5b8476e2" />
