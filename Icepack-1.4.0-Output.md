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

[icepack.bldlog.240523-133907.txt](https://github.com/CICE-Consortium/Icepack/files/15422861/icepack.bldlog.240523-133907.txt)<br>
[icepack.runlog.240523-133945.txt](https://github.com/CICE-Consortium/Icepack/files/15422863/icepack.runlog.240523-133945.txt)<br>
[ice_diag.full_ITD.240523-133945.txt](https://github.com/CICE-Consortium/Icepack/files/15422896/ice_diag.full_ITD.240523-133945.txt)<br>
[ice_diag.icefree.240523-133945.txt](https://github.com/CICE-Consortium/Icepack/files/15422898/ice_diag.icefree.240523-133945.txt)<br>
[ice_diag.land.240523-133945.txt](https://github.com/CICE-Consortium/Icepack/files/15422902/ice_diag.land.240523-133945.txt)<br>
[ice_diag.slab.240523-133945.txt](https://github.com/CICE-Consortium/Icepack/files/15422915/ice_diag.slab.240523-133945.txt)<br>

![ice_diag full_ITD 240523-133945_area_fraction](https://github.com/CICE-Consortium/Icepack/assets/8182814/cb1f8552-51da-48ee-bc18-f1108e467b60)
![ice_diag full_ITD 240523-133945_avg_ice_thickness](https://github.com/CICE-Consortium/Icepack/assets/8182814/92d0234f-bef8-4bdb-b65b-c34c860dd5ee)
![ice_diag full_ITD 240523-133945_avg_snow_depth](https://github.com/CICE-Consortium/Icepack/assets/8182814/2034f224-8206-4dfc-b153-748983576aed)
![ice_diag full_ITD 240523-133945_air_temperature](https://github.com/CICE-Consortium/Icepack/assets/8182814/7a293019-f223-4ea3-af53-0e111d46fa0e)
![ice_diag full_ITD 240523-133945_shortwave_radiation_sum](https://github.com/CICE-Consortium/Icepack/assets/8182814/258877ae-d989-4ef3-b19f-ba5d661378ea)
![ice_diag full_ITD 240523-133945_longwave_radiation](https://github.com/CICE-Consortium/Icepack/assets/8182814/f7eb6751-3775-42e6-90be-d0c8d082cb72)
![ice_diag full_ITD 240523-133945_snowfall](https://github.com/CICE-Consortium/Icepack/assets/8182814/eec74a1e-6035-4f12-a36b-d175252d0700)
![ice_diag full_ITD 240523-133945_avg_salinity](https://github.com/CICE-Consortium/Icepack/assets/8182814/0c3084ff-e48d-42af-b0e4-15d304f1cfd4)
![ice_diag full_ITD 240523-133945_surface_temperature](https://github.com/CICE-Consortium/Icepack/assets/8182814/70f33f52-6a7f-459a-a82c-4a016cf97c36)
![ice_diag full_ITD 240523-133945_outward_longwave_flx](https://github.com/CICE-Consortium/Icepack/assets/8182814/6e0e0943-7ab7-4259-be44-5dc8b1e241a7)
![ice_diag full_ITD 240523-133945_sensible_heat_flx](https://github.com/CICE-Consortium/Icepack/assets/8182814/2cf51387-4772-4b3b-ac32-5187c28d88f5)
![ice_diag full_ITD 240523-133945_latent_heat_flx](https://github.com/CICE-Consortium/Icepack/assets/8182814/5aa02186-67bf-42d4-b445-7052bcca2d2b)
![ice_diag full_ITD 240523-133945_top_melt](https://github.com/CICE-Consortium/Icepack/assets/8182814/598829b8-1afc-4726-a74c-a0f651fadf0f)
![ice_diag full_ITD 240523-133945_bottom_melt](https://github.com/CICE-Consortium/Icepack/assets/8182814/6eadef14-c4c9-4f95-b692-6c0b74f9e4f5)
![ice_diag full_ITD 240523-133945_lateral_melt](https://github.com/CICE-Consortium/Icepack/assets/8182814/13ea1058-e2b5-4405-80c2-a53283e0c3bb)
![ice_diag full_ITD 240523-133945_new_ice](https://github.com/CICE-Consortium/Icepack/assets/8182814/ba37aa02-05b8-4dba-9568-6dabcb11ed19)
![ice_diag full_ITD 240523-133945_congelation](https://github.com/CICE-Consortium/Icepack/assets/8182814/7b7f4e4b-1c2f-4833-b7e7-13762b3d63c2)
![ice_diag full_ITD 240523-133945_intnl_enrgy_chng](https://github.com/CICE-Consortium/Icepack/assets/8182814/72c659e4-5beb-43b3-8f2a-4819f5ce3af6)


## Results From Longer Runs

The x-axis is time (0-10 years) and the y-axis is area fraction (0-1) or mean ice thickness (0-5 m).

1. Full ITD solution

![ice_diag full_ITD 240515-154401_area_fraction](https://github.com/CICE-Consortium/Icepack/assets/12142035/68ac20c6-56a8-4ad4-91fd-3613c5c38acd)
![ice_diag full_ITD 240515-154401_avg_ice_thickness](https://github.com/CICE-Consortium/Icepack/assets/12142035/cf0940e0-ae5e-41f8-b51d-b7fa67f3d09c)

2. Initially ice-free.

![ice_diag icefree 240515-154401_area_fraction](https://github.com/CICE-Consortium/Icepack/assets/12142035/feb61941-37f0-43b6-a1e0-b48a870e3df2)
![ice_diag icefree 240515-154401_avg_ice_thickness](https://github.com/CICE-Consortium/Icepack/assets/12142035/b85b5840-72e8-42d3-9e74-c53d2f1f342d)

3. Initialized with a slab of ice.

![ice_diag slab 240515-154401_area_fraction](https://github.com/CICE-Consortium/Icepack/assets/12142035/7132ada0-831f-41f3-baf0-f4b6c43854d0)
![ice_diag slab 240515-154401_avg_ice_thickness](https://github.com/CICE-Consortium/Icepack/assets/12142035/acf215bf-8860-40f8-91d8-38c63facfe6d)
