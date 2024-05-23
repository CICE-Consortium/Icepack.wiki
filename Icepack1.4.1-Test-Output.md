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

[icepack.bldlog.240523-093212.txt](https://github.com/CICE-Consortium/Icepack/files/15420324/icepack.bldlog.240523-093212.txt)<br>
[icepack.runlog.240523-093420.txt](https://github.com/CICE-Consortium/Icepack/files/15420337/icepack.runlog.240523-093420.txt)<br>
[ice_diag.full_ITD.240523-093420.txt](https://github.com/CICE-Consortium/Icepack/files/15420278/ice_diag.full_ITD.240523-093420.txt)<br>
[ice_diag.icefree.240523-093420.txt](https://github.com/CICE-Consortium/Icepack/files/15420327/ice_diag.icefree.240523-093420.txt)<br>
[ice_diag.land.240523-093420.txt](https://github.com/CICE-Consortium/Icepack/files/15420329/ice_diag.land.240523-093420.txt)<br>
[ice_diag.slab.240523-093420.txt](https://github.com/CICE-Consortium/Icepack/files/15420331/ice_diag.slab.240523-093420.txt)<br>
