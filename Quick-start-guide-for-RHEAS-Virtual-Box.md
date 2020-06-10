# Quick start guide for RHEAS

This documentation is intended to be used with virtualbox image that has RHEAS model and other dependencies pre-installed. More comprehensive RHEAS model documentation can be found at: https://rheas.readthedocs.io/en/latest/

### **Requirements:**
* Virtual Box - version 5.2.28 Windows hosts if you’re on Windows (recommended)
      https://www.virtualbox.org/wiki/Download_Old_Builds_5_2
* Ubuntu .ovr image file with pre-installed OS and required softwares. The VirtualBox image can be found [here](www.com)

### Packages/softwares pre-installed on virtualbox
* OS: Ubuntu 16 (RHEAS has not been tested on latest versions 18 or 19)
* RHEAS (latest develop branch)
* QGIS
* Psycopg 
* Python 


### Importing ubuntu image (.ova) file:
1. Navigate to virtualbox > File > import Appliances
2. Select the provided .ova file path and import with default settings
3. This process may take 10-30 min depending on system speed 

_You may run into Intels VI issue, to fix this under BIOS setting VI needs to be ‘enabled’_

The default credentials for the machine are:

**user:** rheas **password:** pass
 
***

## RHEAS model Steps:


### Test model installation:

Navigate to rheas folder on terminal using  
`$cd RHEAS`

To open terminal enter    
`ctrl+alt+t`

After navigating to RHEAS directory, type following command to see RHEAS help. In addition to seeing RHEAS options, the command will also let us know if the model is available and properly installed:

Running RHEAS with the help switch

.. highlight:: bash

::

./rheas -h

.. compound::

   produces the proper usage command ::

    usage: rheas.py [-h] [-d DB] [-u] config
   
    Runs RHEAS simulation.

    positional arguments:
    config      configuration file
 
    optional arguments:
    -h, --help  show this help message and exit
    -d DB       name of database to connect
    -u          update database

### Available Resources on VM

The image comes loaded with several Kenya related shapefiles are available under `~/RHEAS/data/Ken/` 

Example configuration files for data ingestion as well as nowcast mode are stored under the home directory

As you generate configuration files it is advised to store them in a dedicated confs directory and do not delete any file or directory from the main directory as they may be linked to model executables. 

To create a confs directory type:

`mkdir confs`

from you home directory. 
 

## Data Ingestion

Before running the model, data needs to be ingested into the database 

2-years worth of data is provided with the current installation for a bounding box over Kenya to test and begin early model simulations

### Ingesting additional datasets:
We need to populate a data ingestion configuration file. By defining a domain (min/max latitude and longitude) of the study area. Make sure to have some buffer around the actual study area. This is particularly helpful in cases involving some very coarse resolution datasets and avoids any missing inputs. Next, we need to provide the name of datasets along with the start and end date. In case the end date is not provided, the model would ingest all data from the start date till the latest available date. 
Example of data ingestion file:

[domain]
minlat: -20.0
maxlat: 7.0
minlon: 17.0
maxlon: 60.0

[chirps]
startdate: 2015-1-1
enddate: 2017-12-31

[ncep]
startdate: 2010-1-1

#[smos]
#startdate: 2010-1-1
#enddate: 2017-12-31


In this example, the model will ingest precipitation data from ‘CHIRPS’ whereas temperature and wind data is obtained from ‘NCEP’. Chirps data is downloaded for 3 years (2015-2017) while NCEP is downloaded from 2010 till the latest date available. The section belonging to soil moisture data from SMOS is commented out. The file can be saved as ‘filename.conf’. List of all the datasets their variables, resolution etc.  information can be found at https://rheas.readthedocs.io/en/latest/database.html

Once the ingestion configuration file is created, ingestion scripts can be called from the linux command line:

Navigate to rheas folder  and type:
./bin/rheas -u path/to/ingest/config/file  
 
NOTE: Ingestion may take some time depending on the datasets resolution, connection/transfer speed etc. The best way is to let the ingestion scripts run overnight or over weekends. 


3)	NOWCAST Configuration and simulation

RHEAS model can be run in either ‘nowcast’ or ‘forecast’ modes. And each of these modes can have multiple options to select. We use another configuration file to let the model know which mode we want the model to run the simulations on and under which set of options. 

Nowcast options
----------------------------------
The available options for a nowcast simulation include:

* ``model``: the model(s) to be used for this simulation. Valid options include ``vic`` and ``dssat``; if both models are requested they need to be separated by a comma (*required*)
* ``startdate``: the start date of the simulation in the "year-month-day" format (*required*)
* ``enddate``: the start date of the simulation in the "year-month-day" format (*required*)
* ``name``: name of the simulation (*required*)
* ``basin``: path to a shapefile of the model domain. If not provided, the ``name`` option should correspond to a previously performed simulation
* ``resolution``: spatial resolution of the simulation (*required*) above section defines the mode by declaring that the configuration file is for ‘nowcast’ mode simulation. Next, the file tells the model to run both ‘VIC’ and ‘DSSAT’ models under this configuration. Model selection is followed by start and end dates (of course, these dates should be within the limits of dates used while ingesting the data!) Next line points the model to the shapefile over which the ‘VIC’ simulation would be made. Some Kenya shapefiles (administrative boundaries) are provided with the VM but additional ones can be created either using QGIS (provided with the virtual machine) or ArcGIS software (outside of this VM). The ‘name’ is the simulation name, it is by this name the results will be saved under the database for this particular run. Resolution define the spatial resolution at which the VIC simulations are made. Currently the model can handle 0.25 (~25 km) and 0.05 (~5 km) resolutions. 


After defining the main model simulation options, we select the model specific options. For instance, a VIC configuration is shown below where the model is told to use ‘precipitation’ data from CHIRPS; temperature and wind from NCEP; Further, the model is told to save a state file (a file which stores all the model states i.e. variable, parameter etc. values) at the end of the simulations;  Next, the model initialization is set (default is no and uses random initial values). Then the model is told to look for the initial state file. Then we tell the model to save the results to database (this could be a path to directory where raw VIC files would be dumped). Next option is to select which VIC output we want the model to save. Last two options are for data assimilation and used only when making assimilation runs. Here first we tell the model which satellite based observation we want to assimilate (e.g. soil moisture from SMAP, SMOS, AMSR-E etc. or LAI from MODIS) and then we tell the model the frequency of assimilation which could be daily; weekly or monthly (default is daily, but may take too long to make simulations)      

[vic]
precip: chirps
temperature: ncep
wind: ncep
initialize: yes
save state: path/to/statefile/
initial state: state/vic.state_20130101
save to: db
save: net_short, soil_moist
Observations: smap
Update: weekly




NOTES: 

For this internship work, the DSSAT simulations may not be needed and thus should be taken out while writing the configuration file.
If the simulation is taking too long to complete, you may try to smooth out the high resolution shapefile. This will reduce the number of edges and may speed up the simulation. 
Remember to use new name each time the simulations are made (even if the earlier one failed/terminated). Sometimes, not changing the name may cause unexpected errors within the database.
For this internship, we will be running the model at 5 km resolution (0.05)


 
Notes on DSSAT:
DSSAT should only be run for one year (2 seasons in Kenya) at a time
Set the simulation to end around February of the next year to ensure crops from the short rains can finish
Have to run DSSAT with VIC, save at least net_short and net_long outputs every time



--------	

Useful PSQL commands and example queries

To enter into database type from within main RHEAS directory on terminal: 
$./bin/psql -d rheas  

Here -d is the option for database name. In this case our database is called rheas (the default name for database is the machine name, if ‘rheas’ is not provided the command will try to connect to database named ‘rheasdev’ which does not exist)

Common psql commands and queries

\dt				:  List all tables
\dn				:  List all schemas 
\d tablename 		: Describe table
\d+ tablename		: List columns of table 
\q				: exit postgres
\l				: list all databases
\c dbname 			:switch between database




To start/restart postgres database


./bin/pg_ctl -D data/postgres restart


Inspect a single raster from within QGIS

Create table newname as (select rid, rast from schema.variable where fdate=’2017-06-55’)

A few examples:
	
Create table cdiCheck625 as (select rid, rast from ken_25km_test.cdi where fdate=’2017-06-05’)

Create table SM1Check625 as (select rid, rast from ken_25km_test.soil_moist where fdate=’2017-06-05’ and layer=’1’)


NOTE: avoid using DROP command - may mess up with the database structure

To delete any entry from a table:
DELETE FROM tablename;

To view DSSAT yields (kg/ha) for each ensemble:
SELECT gid, ensemble, max(gwad) FROM ‘schemaname’.dssat GROUP BY ensemble, gid;


To view DSSAT yields for each ensemble sorted by polygon order (for multi-polygon simulations):
SELECT gid, ensemble, max(gwad) FROM ‘schemaname’.dssat GROUP BY ensemble, gid ORDER BY gid;

To view cultivar entries:
SELECT p1,p2,p5,g2,g3,phint from dssat.cultivars; 

create table public.laiTest as (select rid, rast from lai.modis	where fdate = '2017-1-1')

Error running DSSAT: __init__.py is the error location line 493 expecting 6 values have 9 
Solution: update dssat executable

Useful linux commands

ls 		list files or directories within current directory
pwd		path to current directory
cd		change directory
cd ..	takes you back to previous directory
mkdir	make new directory
mv		move file to a new location or used to change filename
cp        copy file(s) from one location to another
chmod	change access mode on files 
tail 	shows the last few lines of a file
rm 		deletes a file
kill		terminates a running command
find		search the system for a filename
grep 	search file for a text pattern
tar		compress a file/directory (tape archive)
vi		visual text editor
use ‘a’ or ‘i’ to get into insert mode 
use esc and :wq to save and exit the file
use esc and :q! to exit the file without saving the changes
   
All of these commands can go with multiple options, help and google will be your best friend and guide in this regard. 
			 		

If something doesn’t work be sure to check that the database is started

