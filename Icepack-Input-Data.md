## Forcing Data

The near surface data required for testing Icepack at a single point can be found at the following anonymous FTP site. The ASCII files provided contain various atmospheric and/or oceanic forcing fields.  Some netCDF files (with metadata) are also available but netCDF is not yet implemented in the Icepack driver. Information on newly updated or added forcing files is described [below](https://github.com/CICE-Consortium/Icepack/wiki/Icepack-Input-Data#updated-files).

Specific instructions for setting up standard tests (e.g. regression, restart) are in the User's Guide section of the documentation. 

There are currently five types of data, including output from [CFSRv2](https://www.ncdc.noaa.gov/data-access/model-data/model-datasets/climate-forecast-system-version2-cfsv2) dataset for 2015, measurements from the Ice Station Polarstern (2004) and N-ICE (2015) field experiments, a monthly climatology based on [Lindsay 1998](https://doi.org/10.1175/1520-0442(1998)011<0313:TVOTEB>2.0.CO;2), and default values representative of winter, spring and summer.  Forcing fields that are unavailable in a chosen data file take default values for the season set in namelist.

Forcing data are available here: ftp://ftp.cgd.ucar.edu/archive/Model-Data/CICE/Icepack_data.tar.gz

### _**FTP from the command line:**_

To access these files from the command line instead of the URLs listed above::

*    $ ftp ftp.cgd.ucar.edu
*    $ Name: [anonymous]
*    $ Password: [user's email address]
*    $ cd /archive/Model-Data/CICE/

Then use standard ftp commands to obtain the relevant files from these subdirectories.

## Directory structure

An example of how testing data is organized follows. We recommend setting up a similar path structure. You will need to set up your own 'inputdata' path, but the organization of the Icepack_data top level directory should follow the structure below and should automatically unpack as so from the ftp's *.tar.gz file. You will need to extract the data from the downloaded *tar.gz file.

```
inputdata = '/glade/p/cesm/pcwg_dev/'  
   ICEPACK_data/
       forcing/
         CFS/
           cfsv2_2015_220_70_01hr.nc
           cfsv2_2015_220_70_01hr.txt
         ISPOL_2004/            
           ISPOL_atm_forcing_05092018.txt
           ISPOL_atm_forcing.txt
           nutrients_daily_ISPOL_WOA_field3.txt
           pop_frc.gx1v3.051202_but_hblt_from_010815_ispol.txt
         NICE_2015/            
           NICE_atm_forcing_05092018.txt
           NICE_atm_forcing.txt
           nutrients_daily_ISPOL_WOA_field3.txt
           oceanmixed_daily_3.txt
        SHEBA
           open_clos_lindsay.dat
```

## Updated Files
A list of file updates or additions will be shown here. We have adopted a convention of appending any new files with `_yyyymmdd` for the date the file was created to better track any file updates or additions. Updated files will be included in the Icepack_data.tar.gz data described above and users will be responsible for downloading and extracting the new files.

### List of new files and date added to ftp tarball
* 

