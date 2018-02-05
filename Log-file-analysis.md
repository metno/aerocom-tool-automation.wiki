After running a number of job using the aerocom-automation-tools you might be interested which parameters ran successfully and which not. The aerocom-automation-tools provide a small tool to do exactly that:

# ATAStats.py
Running ```ATAStats.py -h``` prints out the following help screen:
```
usage: ATAStats.py [-h] [-d DIRECTORY] [-m] [--deletelogs] [-f] [-n] [-v] [-a]

ATAStats: Program to analyse run logs of the aerocom-tool-automation software

optional arguments:
  -h, --help            show this help message and exit
  -d DIRECTORY, --directory DIRECTORY
                        use directory. Defaults to
                        /lustre/storeA/project/aerocom/logs/runlog
  -m, --movelogs        move successfully run log files to <success directory>
  --deletelogs          delete successfully run log files
  -f, --failedonly      list only failed jobs
  -n, --donothing       do nothing, just print, what would be done
  -v, --verbose         be verbose
  -a, --allusers        analyse all logfiles, not just your own
```
As a default, it analyses only log files of the current user. 

At first you might want to delete log files of successfully run jobs from time to time. This is done by running the following command:
```
ATAStats.py --deletelogs
```
To get a list of failed jobs and idea of what went wrong please use  
```
ATAStats.py -f
```
You will get an output like this:
```
Failed:
Model                     | Var          | Year | ObsYear | log file name | Reason
CAM4-Oslo.A2.CTRL         | SCATC550DRY_AER | 9999 | 9999    | xvis-m4a_jang_aerocom-tools_runlog_20170313151002941.log | CHECK: Warning Model CAM4_OSLO_A2_CTRL Var SCATC550DRY_AER not properly read
GEOSCHEM-v822.A2.CTRL     | WET_BC       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313155325247.log | MeanVal = -NaN
GEOSCHEM-v822.A2.CTRL     | WET_SO4      | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313155326451.log | MeanVal = -NaN
GEOS_CHEM_APM.A2.CTRL     | LOAD_BC      | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313155214669.log | CHECK: Warning Model GEOS_CHEM_APM_A2_CTRL Var LOAD_BC not properly read
GEOS_CHEM_APM.A2.CTRL     | LOAD_DUST    | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313155215881.log | CHECK: Warning Model GEOS_CHEM_APM_A2_CTRL Var LOAD_DUST not properly read
GEOS_CHEM_APM.A2.CTRL     | LOAD_SS      | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313155217079.log | CHECK: Warning Model GEOS_CHEM_APM_A2_CTRL Var LOAD_SS not properly read
GLOMAPbin1pt1.A2.CTRL     | DRY_DUST     | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313172855488.log | MeanVal = 0.00000
GLOMAPbin1pt1.A2.CTRL     | EMI_DUST     | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313173000776.log | MeanVal = 0.00000
GLOMAPbin1pt1.A2.CTRL     | LOAD_DUST    | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313173105998.log | CHECK: Warning Model GLOMAPBIN1PT1_A2_CTRL Var LOAD_DUST not properly read
GLOMAPbin1pt1.A2.CTRL     | SCONC_DUST   | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313173111020.log | CHECK: Warning Model GLOMAPBIN1PT1_A2_CTRL Var SCONC_DUST not properly read
GLOMAPbin1pt1.A2.CTRL     | WET_BC       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313173113528.log | MeanVal = -NaN
GLOMAPbin1pt1.A2.CTRL     | WET_DUST     | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313173114757.log | MeanVal = 0.00000
GLOMAPbin1pt1.A2.CTRL     | WET_SO4      | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313173115990.log | MeanVal = -NaN
GLOMAPbin1pt1.A2.CTRL     | WET_SS       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313173117214.log | MeanVal = -NaN
GLOMAPmodev6R.A2.CTRL     | WET_BC       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313173520830.log | MeanVal = -NaN
GLOMAPmodev6R.A2.CTRL     | WET_SO4      | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313173523259.log | MeanVal = -NaN
GLOMAPmodev6R.A2.CTRL     | WET_SS       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313173624769.log | MeanVal = -NaN
GOCART-v4.A2.CTRL         | DRY_DUST     | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174117236.log | MeanVal = 0.00000
GOCART-v4.A2.CTRL         | DRY_SO4      | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174118439.log | MeanVal = 0.00000
GOCART-v4.A2.CTRL         | DRY_SS       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174119684.log | MeanVal = 0.00000
GOCART-v4.A2.CTRL         | EMI_BC       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174120892.log | MeanVal = 0.00000
GOCART-v4.A2.CTRL         | EMI_DUST     | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174222349.log | MeanVal = 0.00000
GOCART-v4.A2.CTRL         | EMI_SO4      | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174223554.log | MeanVal = 0.00000
GOCART-v4.A2.CTRL         | EMI_SS       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174224768.log | MeanVal = 0.00000
GOCART-v4.A2.CTRL         | WET_BC       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174338728.log | MeanVal = 0.00000
GOCART-v4.A2.CTRL         | WET_DUST     | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174339939.log | MeanVal = 0.00000
GOCART-v4.A2.CTRL         | WET_SO4      | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174441400.log | MeanVal = 0.00000
GOCART-v4.A2.CTRL         | WET_SS       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174442941.log | MeanVal = 0.00000
GOCART-v4.A2.PRE          | DRY_DUST     | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313134050538.log | MeanVal = 0.00000
GOCART-v4.A2.PRE          | DRY_SO4      | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313134051789.log | MeanVal = 0.00000
GOCART-v4.A2.PRE          | DRY_SS       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313134053053.log | MeanVal = 0.00000
GOCART-v4.A2.PRE          | EMI_BC       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313134154579.log | MeanVal = 0.00000
GOCART-v4.A2.PRE          | EMI_DUST     | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313134200679.log | MeanVal = 0.00000
GOCART-v4.A2.PRE          | EMI_SO4      | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313134201970.log | MeanVal = 0.00000
GOCART-v4.A2.PRE          | EMI_SS       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313134303460.log | MeanVal = 0.00000
GOCART-v4.A2.PRE          | WET_BC       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313134317071.log | MeanVal = 0.00000
GOCART-v4.A2.PRE          | WET_DUST     | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313134318298.log | MeanVal = 0.00000
GOCART-v4.A2.PRE          | WET_SO4      | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313134319550.log | MeanVal = 0.00000
GOCART-v4.A2.PRE          | WET_SS       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313134320802.log | MeanVal = 0.00000
GOCART-v4Ed.A2.CTRL       | DRY_DUST     | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174444677.log | MeanVal = 0.00000
GOCART-v4Ed.A2.CTRL       | DRY_SO4      | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174546133.log | MeanVal = 0.00000
GOCART-v4Ed.A2.CTRL       | DRY_SS       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174547402.log | MeanVal = 0.00000
GOCART-v4Ed.A2.CTRL       | EMI_BC       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174548649.log | MeanVal = 0.00000
GOCART-v4Ed.A2.CTRL       | EMI_DUST     | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174549859.log | MeanVal = 0.00000
GOCART-v4Ed.A2.CTRL       | EMI_SO4      | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174551077.log | MeanVal = 0.00000
GOCART-v4Ed.A2.CTRL       | EMI_SS       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174552321.log | MeanVal = 0.00000
GOCART-v4Ed.A2.CTRL       | WET_BC       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174806423.log | MeanVal = 0.00000
GOCART-v4Ed.A2.CTRL       | WET_DUST     | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174807733.log | MeanVal = 0.00000
GOCART-v4Ed.A2.CTRL       | WET_SO4      | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174808943.log | MeanVal = 0.00000
GOCART-v4Ed.A2.CTRL       | WET_SS       | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313174910436.log | MeanVal = 0.00000
HadGEM2-ESv0.A2.CTRL      | OD550_DUST   | 2008 | 2008    | xvis-m4a_jang_aerocom-tools_runlog_20170313181423507.log | % Execution halted at: AEROCOM_MANIP_HARMONISEGRID   88
HadGEM2-ESv0.A2.CTRL      | SCONC_SO4    | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313181424750.log | % Execution halted at: AEROCOM_MANIP_HARMONISEGRID   88
HadGEM2-ESv0.A2.CTRL      | WET_SO4      | 2006 | 2006    | xvis-m4a_jang_aerocom-tools_runlog_20170313181528745.log | % Execution halted at: AEROCOM_MANIP_HARMONISEGRID   88

```

At the end of the line you will find a reason why the job did run through if it could identified. This identification might need adjustments for the future.

*In any case the reason is just an indication on what went wrong. For details it is most likely necessary to look into the log file*

Right now the system tries to identify basically three errors:
* Error in the mean  
This error is indicated either with the string `MeanVal = 0.00000` or `MeanVal = -NaN`.  
This error occurs when the overall mean of the read data is either exactly zero or NaN (Note that this means that there was a data file found!). This error points to wrong data. Please check the read data file.

* Program error  
This error is indicated with the string `% Execution halted at: <procedure name> <line no>`  
This basically means that there was some error in the noted program. 

* Data reading error  
This error is indicated with a string like `CHECK: Warning Model GEOS_CHEM_APM_A2_CTRL Var LOAD_BC not properly read`.  
This basically means that for some reason the data reading went wrong. At this point you have to look at the log file to tell what really happened.
