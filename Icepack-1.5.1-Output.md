This sample output allows users to verify their port.  These results are created from Icepack1.4.1 by running

```
./icepack.setup -m derecho -e intel --case basecase -s diag1,run1year
cd basecase
./icepack.build
./icepack.submit
conda activate icepack
../configuration/scripts/tests/timeseries.csh logs/ice_diag.full_ITD.*
```

The standalone Icepack runs 4 different columns (full_ITD, icefree, land, and slab) by default.  Each column uses the same namelist and forcing but different lon/lat locations and different initial conditions.  The log files and "full-ITD" plots from this run are attached below.

[icepack.bldlog.250721-130105.txt](https://github.com/user-attachments/files/21354862/icepack.bldlog.250721-130105.txt)<br>
[icepack.runlog.250721-130452.txt](https://github.com/user-attachments/files/21354863/icepack.runlog.250721-130452.txt)<br>
[ice_diag.full_ITD.250721-130452.txt](https://github.com/user-attachments/files/21354867/ice_diag.full_ITD.250721-130452.txt)<br>
[ice_diag.icefree.250721-130452.txt](https://github.com/user-attachments/files/21354869/ice_diag.icefree.250721-130452.txt)<br>
[ice_diag.land.250721-130452.txt](https://github.com/user-attachments/files/21354870/ice_diag.land.250721-130452.txt)<br>
[ice_diag.slab.250721-130452.txt](https://github.com/user-attachments/files/21354871/ice_diag.slab.250721-130452.txt)<br>

![ice_diag full_ITD 250721-130452_area_fraction](https://github.com/user-attachments/assets/cdc21d5e-155e-437e-8642-0d35e825a74c)
![ice_diag full_ITD 250721-130452_avg_ice_thickness](https://github.com/user-attachments/assets/607dc1b5-07ce-4f81-84ea-fd335b044114)
![ice_diag full_ITD 250721-130452_avg_snow_depth](https://github.com/user-attachments/assets/5c4a00eb-143e-4487-9f00-935efa265711)
![ice_diag full_ITD 250721-130452_air_temperature](https://github.com/user-attachments/assets/5a9616f5-c691-4a82-8170-7ffcdcaca058)
![ice_diag full_ITD 250721-130452_shortwave_radiation_sum](https://github.com/user-attachments/assets/6941b683-5727-4f7f-9d59-a9750adb3d65)
![ice_diag full_ITD 250721-130452_longwave_radiation](https://github.com/user-attachments/assets/cb3cdaf1-3cbf-4685-a1d1-70deb7e091b4)
![ice_diag full_ITD 250721-130452_snowfall](https://github.com/user-attachments/assets/c4450599-7e83-47bc-8283-20ad589c07e0)
![ice_diag full_ITD 250721-130452_avg_salinity](https://github.com/user-attachments/assets/23319cbb-f3a9-4e03-ae25-d747a14e6b33)
![ice_diag full_ITD 250721-130452_surface_temperature](https://github.com/user-attachments/assets/f42b6800-97c2-4104-a329-fdb3b214fe69)
![ice_diag full_ITD 250721-130452_outward_longwave_flx](https://github.com/user-attachments/assets/bfdb9271-4b39-40d9-8734-4f27c1cb410b)
![ice_diag full_ITD 250721-130452_sensible_heat_flx](https://github.com/user-attachments/assets/849abc35-0d15-474a-97ff-ac597abdc72f)
![ice_diag full_ITD 250721-130452_latent_heat_flx](https://github.com/user-attachments/assets/0ab39063-132b-4e0a-933d-324da8222746)
![ice_diag full_ITD 250721-130452_top_melt](https://github.com/user-attachments/assets/5615fa66-28ad-4c3d-925d-360e03e5edcb)
![ice_diag full_ITD 250721-130452_bottom_melt](https://github.com/user-attachments/assets/5ff770c4-e495-420c-98f4-d62d3a9a8ad3)
![ice_diag full_ITD 250721-130452_lateral_melt](https://github.com/user-attachments/assets/86a95ab9-5497-40d8-b6b8-c5cd3eb6a365)
![ice_diag full_ITD 250721-130452_new_ice](https://github.com/user-attachments/assets/f94cb4b8-b1d4-4982-8cb0-d70a9f643ab4)
![ice_diag full_ITD 250721-130452_congelation](https://github.com/user-attachments/assets/d159d87b-0634-4d5a-8947-f3119ee5dada)
![ice_diag full_ITD 250721-130452_intnl_enrgy_chng](https://github.com/user-attachments/assets/1a72a21a-a733-4c18-9dfd-fdff6a159c0c)