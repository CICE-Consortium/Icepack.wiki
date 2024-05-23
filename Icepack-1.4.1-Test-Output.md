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

![ice_diag full_ITD 240523-093420_intnl_enrgy_chng](https://github.com/CICE-Consortium/Icepack/assets/8182814/308d7a24-192d-4650-b2c4-5977b1136f52)
![ice_diag full_ITD 240523-093420_congelation](https://github.com/CICE-Consortium/Icepack/assets/8182814/7eadfe25-ea71-4279-afe1-e2dd80d53ad0)
![ice_diag full_ITD 240523-093420_new_ice](https://github.com/CICE-Consortium/Icepack/assets/8182814/be23dee7-2c0a-424e-8386-94c2800ec9a1)
![ice_diag full_ITD 240523-093420_lateral_melt](https://github.com/CICE-Consortium/Icepack/assets/8182814/4508eb93-0efa-4626-a607-a20f7c4bba8f)
![ice_diag full_ITD 240523-093420_bottom_melt](https://github.com/CICE-Consortium/Icepack/assets/8182814/2e2e5c99-13e3-43d7-b842-f58ac62af29c)
![ice_diag full_ITD 240523-093420_top_melt](https://github.com/CICE-Consortium/Icepack/assets/8182814/ae507805-a83d-4648-bb29-1f165617a5a5)
![ice_diag full_ITD 240523-093420_latent_heat_flx](https://github.com/CICE-Consortium/Icepack/assets/8182814/b93df009-fcce-4f27-b59b-478bc8412e51)
![ice_diag full_ITD 240523-093420_sensible_heat_flx](https://github.com/CICE-Consortium/Icepack/assets/8182814/061f85f2-bc61-43b1-848f-26f3bf04b8df)
![ice_diag full_ITD 240523-093420_outward_longwave_flx](https://github.com/CICE-Consortium/Icepack/assets/8182814/1be326fa-2dc2-43ad-a546-a63795a578ee)
![ice_diag full_ITD 240523-093420_surface_temperature](https://github.com/CICE-Consortium/Icepack/assets/8182814/4edfb016-743d-4198-9a1d-0e4ea4533f3a)
![ice_diag full_ITD 240523-093420_avg_salinity](https://github.com/CICE-Consortium/Icepack/assets/8182814/806693f0-ee76-48cb-915d-572d5b957291)
![ice_diag full_ITD 240523-093420_snowfall](https://github.com/CICE-Consortium/Icepack/assets/8182814/051c1e63-8465-497b-824e-63a2284d2e81)
![ice_diag full_ITD 240523-093420_longwave_radiation](https://github.com/CICE-Consortium/Icepack/assets/8182814/e9f56638-3a3a-4c61-b624-18f9a9f07e59)
![ice_diag full_ITD 240523-093420_shortwave_radiation_sum](https://github.com/CICE-Consortium/Icepack/assets/8182814/e3b2cc13-017c-40c8-bee8-2731bf1ca821)
![ice_diag full_ITD 240523-093420_air_temperature](https://github.com/CICE-Consortium/Icepack/assets/8182814/0f781a6b-6ec1-4fa4-814d-37617e21061f)
![ice_diag full_ITD 240523-093420_avg_snow_depth](https://github.com/CICE-Consortium/Icepack/assets/8182814/fdcc513c-39ca-4283-a5eb-f744b2690601)
![ice_diag full_ITD 240523-093420_avg_ice_thickness](https://github.com/CICE-Consortium/Icepack/assets/8182814/da227df3-03f0-4eba-87ff-d47547de0699)
![ice_diag full_ITD 240523-093420_area_fraction](https://github.com/CICE-Consortium/Icepack/assets/8182814/3a805e6e-0244-4fce-8107-3f540c6131ac)
