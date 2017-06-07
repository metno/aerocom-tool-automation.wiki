# Example collection
This page is at the moment mainly intended to make the usage for JG easier.  
It uses a more low level way of using the automation-tools.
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