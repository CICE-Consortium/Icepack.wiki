This sample output allows users to verify their port.  These results are created from Icepack1.5.0 by running

```
./icepack.setup -m conda -e macos --case basecase -s diag1,run1year
cd basecase
./icepack.build
./icepack.submit
conda activate icepack
../configuration/scripts/tests/timeseries.csh logs/ice_diag.full_ITD.*
```

The standalone Icepack runs 4 different columns (full_ITD, icefree, land, and slab) by default.  Each column uses the same namelist and forcing but different lon/lat locations and different initial conditions.  The log files and "full-ITD" plots from this run are attached below.

[icepack.bldlog.241116-003337](https://github.com/user-attachments/files/17822572/icepack.bldlog.241116-003337.txt)<br>
[icepack.runlog.241116-003437](https://github.com/user-attachments/files/17822573/icepack.runlog.241116-003437.txt)<br>
[ice_diag.full_ITD.241116-003437](https://github.com/user-attachments/files/17822575/ice_diag.full_ITD.241116-003437.txt)<br>
[ice_diag.icefree.241116-003437](https://github.com/user-attachments/files/17822576/ice_diag.icefree.241116-003437.txt)<br>
[ice_diag.land.241116-003437](https://github.com/user-attachments/files/17822585/ice_diag.land.241116-003437.txt)<br>
[ice_diag.slab.241116-003437](https://github.com/user-attachments/files/17822579/ice_diag.slab.241116-003437.txt)<br>

![ice_diag full_ITD 241116-003437_area_fraction](https://github.com/user-attachments/assets/cd8cf7a0-73c2-4aae-814b-689797a43343)
![ice_diag full_ITD 241116-003437_avg_ice_thickness](https://github.com/user-attachments/assets/976eeb6d-c741-49f9-9b31-5bb646eeb9fe)
![ice_diag full_ITD 241116-003437_avg_snow_depth](https://github.com/user-attachments/assets/06e82153-4ee0-4abe-95b4-d89fed7d6e04)
![ice_diag full_ITD 241116-003437_air_temperature](https://github.com/user-attachments/assets/819716c6-f646-4703-9370-cf68340573d8)
![ice_diag full_ITD 241116-003437_shortwave_radiation_sum](https://github.com/user-attachments/assets/d1f71fcf-20e7-4d66-b8c7-7535a1bff436)
![ice_diag full_ITD 241116-003437_longwave_radiation](https://github.com/user-attachments/assets/e47eb8cf-fdf9-4ba0-84ce-02f60650c58a)
![ice_diag full_ITD 241116-003437_snowfall](https://github.com/user-attachments/assets/2d27bb70-eed3-4507-84e4-b4cfa5c93867)
![ice_diag full_ITD 241116-003437_avg_salinity](https://github.com/user-attachments/assets/22890084-6ebd-4408-92a1-d1410a701f70)
![ice_diag full_ITD 241116-003437_surface_temperature](https://github.com/user-attachments/assets/7cc97f9f-3f51-42b0-bb91-79d243b62804)
![ice_diag full_ITD 241116-003437_outward_longwave_flx](https://github.com/user-attachments/assets/7ae2a3e5-a650-4cf9-9ee6-6b35b3d3149e)
![ice_diag full_ITD 241116-003437_sensible_heat_flx](https://github.com/user-attachments/assets/19fb2285-62cb-4f00-aa9a-f35df5bdc0ab)
![ice_diag full_ITD 241116-003437_latent_heat_flx](https://github.com/user-attachments/assets/e400c836-3797-4c49-8b58-7aae7dab8378)
![ice_diag full_ITD 241116-003437_top_melt](https://github.com/user-attachments/assets/7312d833-7d27-4e52-98a8-2fe1718614ec)
![ice_diag full_ITD 241116-003437_bottom_melt](https://github.com/user-attachments/assets/7b078f13-968a-41b3-9700-77798958c00e)
![ice_diag full_ITD 241116-003437_lateral_melt](https://github.com/user-attachments/assets/0ed672e6-2446-4d16-acbf-198604b988f6)
![ice_diag full_ITD 241116-003437_new_ice](https://github.com/user-attachments/assets/76cfd824-8ce0-4f9d-9dc5-233064874ddc)
![ice_diag full_ITD 241116-003437_congelation](https://github.com/user-attachments/assets/b8005dac-0764-4740-8cda-0416501575c9)
![ice_diag full_ITD 241116-003437_intnl_enrgy_chng](https://github.com/user-attachments/assets/20701049-4d65-4b8c-a4c7-09548b18e4c6)

