# Example collection
Collection of different usages of the aerocom-automation-tools.

## most basic usage:
The most basic usage will plot all variables and all years using the default observations network of all given models:
```
aerocom-tool-automation.py IASI_LMD_V2.2.DN
```
The models are searched at the following locations on the file system 
(please replace ```${BASEDIR}``` with ```/lustre/storeA/project/aerocom/```):
```
${BASEDIR}aerocom-users-database/ECMWF/,
  ${BASEDIR}aerocom-users-database/C3S-Aerosol/,
  ${BASEDIR}aerocom1/,
  ${BASEDIR}aerocom2/,
  ${BASEDIR}aerocom-users-database/ECLIPSE,
  ${BASEDIR}aerocom-users-database/SATELLITE-DATA/,
  ${BASEDIR}aerocom-users-database/CCI-Aerosol/CCI_AEROSOL_Phase2/,
  ${BASEDIR}aerocom-users-database/ACCMIP/,
  ${BASEDIR}aerocom-users-database/ECMWF/,
  ${BASEDIR}aerocom2/EMEP_COPERNICUS/,
  ${BASEDIR}aerocom2/EMEP/,
  ${BASEDIR}aerocom2/EMEP_GLOBAL/,
  ${BASEDIR}aerocom2/EMEP_SVN_TEST/,
  ${BASEDIR}aerocom2/NorESM_SVN_TEST/,
  ${BASEDIR}aerocom2/INCA/,
  ${BASEDIR}aerocom-users-database/HTAP-PHASE-I/,
  ${BASEDIR}aerocom-users-database/HTAP-PHASE-II/,
  ${BASEDIR}aerocom-users-database/AEROCOM-PHASE-I/,
  ${BASEDIR}aerocom-users-database/AEROCOM-PHASE-II/,
  ${BASEDIR}aerocom-users-database/AEROCOM-PHASE-III/,
  ${BASEDIR}aerocom-users-database/AEROCOM-PHASE-III/OsloCTM3_TEST/,
  ${BASEDIR}aerocom-users-database/AEROCOM-PHASE-III-Trend/,
  ${BASEDIR}aerocom-users-database/CCI-Aerosol/CCI_AEROSOL_Phase1/,
  ${BASEDIR}aerocom-users-database/AEROCOM-PHASE-II-IND3/,
  ${BASEDIR}aerocom-users-database/AEROCOM-PHASE-II-IND2/,

```
## check which jobs are still running
The jobs are run under the control of gnu screen to enable logging the the idl output. Still running jobs can be seen using the command
```
screen -ls
```
The output will look like this:
```
There are screens on:
	175115.ECMWF_OSUITE_NRT_od550so4_2018_xvis-m4a	(30. juli 2018 kl. 08.27 +0000)	(Detached)
	174825.ECMWF_OSUITE_NRT_od550oa_2018_xvis-m4a	(30. juli 2018 kl. 08.27 +0000)	(Detached)
	174642.ECMWF_OSUITE_NRT_od550dust_2018_xvis-m4a	(30. juli 2018 kl. 08.27 +0000)	(Detached)
	174513.ECMWF_OSUITE_NRT_od550bc_2018_xvis-m4a	(30. juli 2018 kl. 08.27 +0000)	(Detached)
	174369.ECMWF_OSUITE_NRT_od550aer_2018_xvis-m4a	(30. juli 2018 kl. 08.27 +0000)	(Detached)
	174076.ECMWF_OSUITE_NRT_alertdust_2018_xvis-m4a	(30. juli 2018 kl. 08.27 +0000)	(Detached)
	173919.ECMWF_OSUITE_NRT_alertaer_2018_xvis-m4a	(30. juli 2018 kl. 08.27 +0000)	(Detached)

```
The model name the variable name and the year is indicated in the name of the screen session.

## usage for the C3S Aerosol project
For the C3S_Aerosol project we need the following parameters:
* always use htap filters (works only with 1 x 1 degrees model resolution and global coverage)
* turn on satellite flag (removes observations in the time series plots where there are no 'model' data)

### standard plot for new retrieval version (satellite flag missing at the moment)
```
aerocom-tool-automation.py -v --htapfilters AATSR_SU_v4.3
```

### run only AODTREND and AODTREND95 filters for the variable od550aer

```
aerocom-tool-automation.py -v --aodtrends -v od550aer IASI_LMD_V2.2.AN
```
note that --aodtrends runs these filters **only**

## EMEP usage
This section describes the usage with the EMEP model and it's speciality that it needs a data conversion to aerocom format first.  
The EMEP model can be run using a lat-lon coordinates or polar stereographic coordinates. If the run to be analysed is using polar stereographic coordinates, the model data needs to be re-projected to lat-lon using cdo as well.
### lat-lon grid
The script to convert EMEP model data to an aerocom compatible form is on the PPI:
```
/home/aerocom/bin/EMEPLatLon2AerocomLatLon.sh
```

The parameters are as follows:
```
usage: ./EMEPLatLon2AerocomLatLon.sh <input file> <model name> <data year> <output dir>
```
Input file is the standard EMEP output file usually named `Base_day.nc`

## polar stereographic grid
The conversion script is named 
```
/home/aerocom/bin/EMEPPolar2AerocomLatLon.sh
```
The parameters are:
```
usage: /home/aerocom/bin/EMEPPolar2AerocomLatLon.sh <input file> <model name> <data year> <output dir>
```
Note that the output directory has to exist and if the data should be used the name of the last folder should be the same as the model name.

So, the data preparation boils down to the following commands:
```
cd /lustre/storeA/project/aerocom/aerocom2/EMEP_SVN_TEST/
mkdir -p EMEP_TEST_rv4_14.2017.ReportingTest/renamed
/home/aerocom/bin/EMEPPolar2AerocomLatLon.sh /lustre/storeB/project/fou/kl/emep/ModelRuns/2017_REPORTING/TEST_rv4_14.2015/Base_day.nc EMEP_TEST_rv4_14.2017.ReportingTest 2015 EMEP_TEST_rv4_14.2017.ReportingTest/renamed
```
## plotting Observations only (for observations data updates)
note that the --obsnetwork switch is mandatory here. 
### plot AERONET Sun version 3 level 2.0; all years; all variables:
```
aerocom-tool-automation.py --obsnetwork AeronetSunV3L20Daily -v OBSERVATIONS-ONLY
```
### plot AERONET SDA version 3 level 2.0; all years; all variables:
```
aerocom-tool-automation.py --obsnetwork AeronetSDAV3L20Daily -v OBSERVATIONS-ONLY
```

### plot AERONET SDA version 3 level 2.0; year 2012; all variables:
```
aerocom-tool-automation.py --obsnetwork AeronetSDAV3L20Daily --modelyear 2012 -v OBSERVATIONS-ONLY
```

### plot AERONET SDA version 3 level 2.0; year 2012; variable od550gt1aer:
```
aerocom-tool-automation.py --obsnetwork AeronetSDAV3L20Daily --variable od550gt1aer --modelyear 2012 -v OBSERVATIONS-ONLY
```

## aerocom-tools in other directory than ${HOME}/aerocom-tools:
```
aerocom-tool-automation.py --tooldir /home/jang/data/aerocom-tools/ -v CAM4-Oslo-Vcmip5emi2000.A2.CTRL
```