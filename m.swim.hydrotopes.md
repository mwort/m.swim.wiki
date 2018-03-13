[![GRASS logo](img/grass_logo.png)](index.html)

------------------------------------------------------------------------

NAME
----

***m.swim.hydrotopes.py*** - Soil and Water Integrated Model (SWIM) preprocessor: hydrotopes
KEYWORDS
--------

SYNOPSIS
--------

**m.swim.hydrotopes.py**

**m.swim.hydrotopes.py --help**
**m.swim.hydrotopes.py** \[-**ck**\] **subbasins**=*name* **landuse**=*name* **soil**=*name* **strfilepath**=*path* **hydrotopes**=*name* \[**contours**=*ints or list of ints*\] \[**contourrast**=*existing rast of elevation contours or to be created*\] **elevation**=*name* \[**management**=*name*\] \[**wetland**=*name*\] \[**glaciers**=*name*\] \[**more**=*name*\[,*name*,...\]\] \[--**overwrite**\] \[--**help**\] \[--**verbose**\] \[--**quiet**\] \[--**ui**\]

### Flags:

**-c**  
include contours, either create if contours given or use contourrast

**-k**  
Keep intermediat files (include \_\_ in names)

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

**subbasins**=*name* **\[required\]**  
Subbasin raster map

**landuse**=*name* **\[required\]**  
Land use raster map in SWIM land use classification

**soil**=*name* **\[required\]**  
Soil raster map classified to SWIM soil files

**strfilepath**=*path* **\[required\]**  
Path where structure file will be written

**hydrotopes**=*name* **\[required\]**  
Name of hydrotope raster to be created

Default: *hydrotopes*

**contours**=*ints or list of ints*  
Elevation contours to include in hydrotopes \[optional, if set, DEM in Subbasins also needs to be set\]

**contourrast**=*existing rast of elevation contours or to be created*  
Elevation contours to include in hydrotopes \[optional, if set, DEM in Subbasins also needs to be set\]

Default: *contours*

**elevation**=*name* **\[required\]**  
Elevation raster

**management**=*name*  
Raster name (if not given, column is filled with default)

**wetland**=*name*  
Raster name (if not given, column is filled with default)

**glaciers**=*name*  
Raster name (if not given, column is filled with default)

**more**=*name\[,*name*,...\]*  
More rasters maps included in hydrotopes \[optional\]

DESCRIPTION<span style="font-style: italic;"></span>
----------------------------------------------------

The <span style="font-weight: bold;">m.swim.hydrotopes</span> module computes the hydrotopes (or Hydrological Response Units/HRU) and writes this information to the SWIM structure file.
### Structure file (.str)

The full path to the structure file should be given to the <span style="font-weight: bold;">strfilepath</span>. As the different versions of SWIM require different columns in the .str file, the output file may have to be adapted to each project. The standard columns are:
 *subbasinID  landuseID  soilID  \[elevation\]  \[more,more,...\]  area  cells*
 ...
 0                 0                0            ...                                        0         0
 The <span style="font-weight: bold;">elevation</span> is only included if any of the contours options are set (see below) and the more column(s) are those raster maps set in the <span style="font-weight: bold;">more</span> argument. The last line of the .str file is filled with nills.
### Contours

Elevation contours can be calculated if needed by setting the <span style="font-weight: bold;">-c</span> flag and giving the elevation argument and setting either the <span style="font-weight: bold;">contours</span> argument with elevation breaks (e.g. <span style="font-family: Courier New,Courier,monospace;">contours=100,300,500,...</span>) or intervals (e.g. <span style="font-family: Courier New,Courier,monospace;">contours=100</span>) or by setting the raster map to the <span style="font-weight: bold;">countourrast</span> argument. The <span style="font-weight: bold;">contours</span> argument takes precedence over the <span style="font-weight: bold;">contourrast</span> argument and the <span style="font-weight: bold;">contourrast</span> argument becomes the output argument for the resultant contours raster. When recalculating the hydrotopes, the execution time can be reduced by leaving out the <span style="font-weight: bold;">contours</span> argument, i.e. picking up the contours raster that has already been created.
 **
NOTES
-----

All input maps should be interger rasters (CELL rasters), i.e.<span style="font-family: Courier New,Courier,monospace;"> r.stats &lt;raster&gt;</span> should give discrete values, not value ranges.
 Although this module has been tested, it is still in beta mode and hasn't been extensively error coded. Please report unexplained errors to the author (see below).
EXAMPLE
-------

Setting up a SWIM project in the North Carolina (basic) testing location:
 Create a new mapset and set region:
    g.mapset -c mapset=subbasins
    g.region rast=elevation@PERMANENT

### Stations

Create a stations point vector map:
    echo "x|y|name|subbsize
    640579|215607|outlet|0.1
    640388|216617|headwater|0.05" > stations.dat
    v.in.ascii input=stations.dat out=stations x=1 y=2 columns='x int, y int, name varchar(20), subbsize double' skip=1

### Subbasins

Make subbasins (default output arguments):
    m.swim.subbasins elevation=elevation@PERMANENT stations=stations upthresh=0.1 subbasins=subbasins

 In addition to the subbasins vector and raster map, this also produces catchment raster and vector maps, accumulation, drainage, streams, slopesteepness and slopelength rasters (as needed by the subsequent m.swim.\* modules) by default.
### Hydrotopes

Calculate hydrotopes with the subbasins, landuse and soil raster maps:
    m.swim.hydrotopes subbasins=subbasins landuse=landuse@PERMANENT soil=soils@PERMANENT strfilepath=mypro.str hydrotopes=hydrotopes

Alternatively, contours (either as interval or list of breaks through the <span style="font-weight: bold;">controus</span> argument; or as a raster map through the <span style="font-weight: bold;">contourrast</span> argument) and <span style="font-weight: bold;">more</span> maps can be used to further subdevide the hydrotopes:
    m.swim.hydrotopes subbasins=subbasins landuse=landuse@PERMANENT soil=soils@PERMANENT -c contours=50 \
                      elevation=elevation@PERMANENT more=geology@PERMANENT strfilepath=mypro.str

This implicitly creates a raster called contours and one called hydrotopes (as default names given for the <span style="font-weight: bold;">hydrotopes</span> and <span style="font-weight: bold;">contourrast</span> arguments).
 **
SEE ALSO
--------

[m.swim.subbasins](m.swim.subbasins.html), [r.watershed](r.watershed.html), [m.swim.substats](m.swim.substats.html), [m.swim.routing](m.swim.routing.html)
 Documentation \[external\]: [m.swim](http://www.pik-potsdam.de/%7Ewortmann/m.swim/doc/)
 [](m.swim.routing.html)
AUTHORS
-------

Michel Wortmann, Potsdam Institute for Climate Impact Research (wortmann@pik-potsdam.de)
*Last changed: $Date: 2013-07-31 10:45:15 -0700 (Wed, 31 Jul 2013) $*


