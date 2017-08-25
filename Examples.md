# Example collection
This page is at the moment mainly intended to make the usage for JG easier.  
It uses mostly a more low level way of using the automation-tools.

## aerocom-tools in other directory than ${HOME}/aerocom-tools:
```
aerocom-tool-automation.py --tooldir /home/jang/data/aerocom-tools/ -v CAM4-Oslo-Vcmip5emi2000.A2.CTRL
```
## plot observations only (here: new AeronetSun2.0 daily data)
note that the --modelyear switch is used to plot certain years
```
aerocom-tool-automation.py --tooldir /home/jang/data/aerocom-tools/ -v --variable od550aer --modelyear 2000 --obsnetwork AeronetSunSDADaily OBSERVATIONS-ONLY
```
## CCI Aerosol phase 2
Usage to plot new satellite retrievals  IASI_DLR.v5.2.*

* plot IASI_ULB.v8.DN,IASI_ULB.v8.AN,IASI_ULB.v8.All
```
cd data/aerocom-tool-automation/WriteIDLIncludeFile
./WriteIDLIncludeFile.py od550gt1aer IASI_ULB.v8.DN,IASI_ULB.v8.AN,IASI_ULB.v8.All ../../aerocom-tools/batching/CCI_IASI_od550gt1aer.pro ../../aerocom-tools/batching/CCI_IASI_DLR.v5.2.txt 2007,2008,2009,2010,2011,2012,2013,2014,2015,2016 --htapfilters
cd 
cd data/aerocom-tools
./StartBatchParam_MT_log.sh batching/CCI_IASI_od550gt1aer.pro batching/CCI_IASI_DLR.v5.2.txt
```
* run only AODTREND and AODTREND95 filters for the variable od550aer
```
cd ~/data/aerocom-tool-automation/WriteIDLIncludeFile
./WriteIDLIncludeFile.py od550aer AATSR_ADV.v2.30_plume,AATSR_ORAC_v4.01,AATSR_SU_v4.3,AATSR_ensemble.v2.6 ../../aerocom-tools/batching/CCI_latest_AODTREND_od550aer.pro ../../aerocom-tools/batching/CCI_latest.txt 2002,2003,2004,2005,2006,2007,2008,2009,2010,2011,2012 --aodtrend
cd ~/data/aerocom-tools
./StartBatchParam_MT_log.sh batching/CCI_latest_AODTREND_od550aer.pro batching/CCI_latest.txt
```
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
