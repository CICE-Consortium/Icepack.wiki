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

[icepack.bldlog.240523-133907.txt](https://github.com/CICE-Consortium/Icepack/files/15422861/icepack.bldlog.240523-133907.txt)
[icepack.runlog.240523-133945.txt](https://github.com/CICE-Consortium/Icepack/files/15422863/icepack.runlog.240523-133945.txt)
[ice_diag.full_ITD.240523-133945.txt](https://github.com/CICE-Consortium/Icepack/files/15422896/ice_diag.full_ITD.240523-133945.txt)
[ice_diag.icefree.240523-133945.txt](https://github.com/CICE-Consortium/Icepack/files/15422898/ice_diag.icefree.240523-133945.txt)
[ice_diag.land.240523-133945.txt](https://github.com/CICE-Consortium/Icepack/files/15422902/ice_diag.land.240523-133945.txt)
[ice_diag.slab.240523-133945.txt](https://github.com/CICE-Consortium/Icepack/files/15422915/ice_diag.slab.240523-133945.txt)


Results From Longer Runs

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
