See the User Guide [testing section](https://cice-consortium.github.io/Icepack/user_guide/ug_testing.html) for more detailed information about testing Icepack including how to run standard tests (e.g. regression) and report test results.

## Forcing Data

The near surface data required for testing Icepack at a single point can be found at the following anonymous FTP site. The ASCII files provided contain various atmospheric and/or oceanic forcing fields.  Some netCDF files (with metadata) are also available but netCDF is not yet implemented in the Icepack driver.  There are currently five types of data, including output from [CFSRv2](https://www.ncdc.noaa.gov/data-access/model-data/model-datasets/climate-forecast-system-version2-cfsv2) dataset for 2015, measurements from the Ice Station Polarstern (2004) and N-ICE (2015) field experiments, a monthly climatology based on [Lindsay 1998](https://doi.org/10.1175/1520-0442(1998)011<0313:TVOTEB>2.0.CO;2), and default values representative of winter, spring and summer.  Forcing fields that are unavailable in a chosen data file take default values for the season set in namelist.

Further information about the data sets can be found in the [User Guide](https://cice-consortium.github.io/Icepack/user_guide/ug_running.html#forcing-data).

Data are available here: ftp://ftp.cgd.ucar.edu/archive/Model-Data/CICE/Icepack_data.tar.gz

To access these files from the command line instead of the URLs listed above:

$ ftp ftp.cgd.ucar.edu

$ Name: [anonymous]

$ Password: [user's email address]

$ cd /archive/Model-Data/CICE/

The use standard ftp commands to obtain the relevant files from these subdirectories.

## Test results

Test results are posted on a separate [Test-Results github page](https://github.com/CICE-Consortium/Test-Results/wiki).
