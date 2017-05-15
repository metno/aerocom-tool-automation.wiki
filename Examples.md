# Example collection
This page is at the moment mainly intended to make the usage for JG easier. 
## CCI Aerosol phase 2
Usage to plot new satellite retrievals  IASI_DLR.v5.2.*

plot IASI_ULB.v8.DN,IASI_ULB.v8.AN,IASI_ULB.v8.All
```
cd data/aerocom-tool-automation/WriteIDLIncludeFile
./WriteIDLIncludeFile.py od550gt1aer IASI_ULB.v8.DN,IASI_ULB.v8.AN,IASI_ULB.v8.All ../../aerocom-tools/batching/CCI_IASI_od550gt1aer.pro ../../aerocom-tools/batching/CCI_IASI_DLR.v5.2.txt 2007,2008,2009,2010,2011,2012,2013,2014,2015,2016 --htapfilters
cd 
cd data/aerocom-tools
./StartBatchParam_MT_log.sh batching/CCI_IASI_od550gt1aer.pro batching/CCI_IASI_DLR.v5.2.txt
```
