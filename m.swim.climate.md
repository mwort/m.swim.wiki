[![GRASS logo](img/grass_logo.png)](index.html)

------------------------------------------------------------------------

NAME
----

***m.swim.climate.py*** - Soil and Water Integrated Model (SWIM) climate input preprocessor
KEYWORDS
--------

[hydrological modelling, SWIM, climate interpolation](hydrological_modelling,_SWIM,_climate_interpolation.html)
SYNOPSIS
--------

**m.swim.climate.py**

**m.swim.climate.py --help**
**m.swim.climate.py** \[-**epdk**\] \[**subbasins**=*name*\] \[**elevation**=*name*\] \[**climstations**=*name*\] \[**stationelevation**=*name*\] \[**fnames**=*name*\] \[**ext**=*name*\] \[**datadir**=*path*\] \[**nodata**=*value*\] \[**method**=*method*\] \[**start**=*DD.MM.YYYY*\] \[**end**=*DD.MM.YYYY*\] \[**minnb**=*int*\] \[**maxnb**=*int*\] \[**maxdist**=*float*\] \[**outdir**=*path*\] \[**grid**=*name*\] \[**res**=*float*\] \[**ncinfopath**=*path/myproj.dat*\] \[--**overwrite**\] \[--**help**\] \[--**verbose**\] \[--**quiet**\] \[--**ui**\]

### Flags:

**-e**  
Elevation correction with daily lapse rates

**-p**  
Precipitation correction

**-d**  
Predefined grid, will be 'grown' onto subbasin area if smaller

**-k**  
Keep intermediate files (those named \*\_\_\*)

**--overwrite**  
Allow output files to overwrite existing files

**--help**  
Print usage summary

**--verbose**  
Verbose module output

**--quiet**  
Quiet module output

**--ui**  
Force launching GUI dialog

### Parameters:

**subbasins**=*name*  
Subbasins vector or raster

Subbasins for which climate data will be interpolated

**elevation**=*name*  
Name of column with subbasin elevation

**climstations**=*name*  
Climate stations vector

Climate stations from which to interpolate

**stationelevation**=*name*  
Name of column with elevations of climate stations

**fnames**=*name*  
Name of column with filenames/ids (filenames: fnames.ext)

**ext**=*name*  
Extension of climate input files

**datadir**=*path*  
Folder with climate data files

Default: *.*

**nodata**=*value*  
No data value

**method**=*method*  
Interpolation method

Options: *IDW, Kriging*

**start**=*DD.MM.YYYY*  
Start date

**end**=*DD.MM.YYYY*  
End date

**minnb**=*int*  
Minimum neighbours

**maxnb**=*int*  
Maximum neighbours

**maxdist**=*float*  
Maximum distance of search radius \[km\]

**outdir**=*path*  
Path where all output will be written

Output files written: stationfile.dat, virtualstationfile.dat

Default: *.*

**grid**=*name*  
Name of new or old grid vector

Resulting climate grid area vector with centroids and table or if -d existing grid vector with lon & lat columns

**res**=*float*  
grid size in degrees

Default: *0.5*

**ncinfopath**=*path/myproj.dat*  
path/name of the nc info file that will be written

DESCRIPTION
-----------

Simple module to write the stationfile and virutalstationfile for the R interpolation script (von T. Vetter).

