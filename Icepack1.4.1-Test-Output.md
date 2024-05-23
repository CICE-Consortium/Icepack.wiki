This sample output allows users to verify their port.  These results are created from Icepack1.4.1 by running

`./icepack.setup -m conda -e macos --case basecase -s diag1,run1year`
`cd basecase`
`./icepack.build`
`./icepack.submit`
`conda activate icepack`
`../configuration/scripts/tests/timeseries.csh logs/ice_diag.full_ITD.*`

The log files and plots are attached below.
