The [searchable online documentation](https://cice-consortium.github.io/Icepack/user_guide/ug_testing.html) provides more detailed information about testing Icepack including how to run standard tests (e.g. regression) and report test results.

## Forcing Data

The near surface data required for testing Icepack at a single point can be found at the following anonymous FTP site. The NetCDF and ASCII files provided contain downwelling longwave and shortwave fluxes, latent and sensible heat fluxes, precipitation rate, and near surface potential temperature and specific humidity. The metadata for these fields is contained in the NetCDF files and as a header in the ASCII files.

_Beaufort Sea data:_

These data are for a single point in the Beaufort Sea (70N, 220W). These contain 1 year of hourly forcing for the period of January 1, 2015 (00:00UTC) to December 31, 2015 (23:00UTC) from the [CFSRv2](https://www.ncdc.noaa.gov/data-access/model-data/model-datasets/climate-forecast-system-version2-cfsv2) dataset. 
Data are available here: ftp://ftp.cgd.ucar.edu/archive/Model-Data/CICE/Icepack_data.tar.gz


To access these files from the command line instead of the URLs listed above:

$ ftp ftp.cgd.ucar.edu

$ Name: [anonymous]

$ Password: [user's email address]

$ cd /archive/Model-Data/CICE/

The use standard ftp commands to obtain the relevant files from these subdirectories.

## Test results

Test results are posted on a separate [Test-Results github page](https://github.com/CICE-Consortium/Test-Results/wiki).
