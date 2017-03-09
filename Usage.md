The package aerocom-tool-automation consists of several programs that might also quite handy to use separately. They provide all a command line interface which is described below. They all provide a help page if you set the -h switch.  


Please note that there is one important difference to the aerocom-tools: **The automation software uses the variable names from the aerocom protocol (e.g. od550aer) and not those used by the aerocom-tools (e.g. OD550_AER).**

The most basic usage is to just start the aerocom-automation-tools for a single model. This is done using the main script aerocom-tool-automation.py.

# aerocom-tool-automation.py

To start the aerocom-automation-tools for e.g. the model **CAM4-Oslo.A2.CTRL** just type the following command into a shell on one of the PPI login machines:
```
aerocom-tool-automation.py CAM4-Oslo.A2.CTRL
```
There's more things one can supply via the command line:  
```
jang@xvis-m4a:~/data/aerocom-tool-automation$ ./aerocom-tool-automation.py -h
usage: aerocom-tool-automation.py [-h] [--obsyear OBSYEAR] [--tooldir TOOLDIR]
                                  [--nosend] [-v] [--script SCRIPT] [--debug]
                                  [--numcpu NUMCPU] [--idl IDL] [-o OUTPUTDIR]
                                  model

aerocom-automation-tools Program to automate aerocom-tool plotting based on
just the model name

positional arguments:
  model                 model names to use; can be a comma separated list;

optional arguments:
  -h, --help            show this help message and exit
  --obsyear OBSYEAR     observation years to run; use 9999 for climatology,
                        leave out for same as model year
  --tooldir TOOLDIR     set the directory of the aerocom-tools; if unset
                        ${HOME}/aerocom-tools/ will be used
  --nosend              switch off webserver upload
  -v, --verbose         switch on verbosity
  --script SCRIPT       script to start; defaults to
                        <tooldir>/StartScreenWithLogging.sh
  --debug               switch on debug mode: Do NOT start idl, just print
                        what would be done
  --numcpu NUMCPU       Number of Processes to start. Default is using half of
                        the number of logical cores available.
  --idl IDL             location of the idl binary. Uses $IDL_DIR/bin/idl as
                        default
  -o OUTPUTDIR, --outputdir OUTPUTDIR
                        directory where the idl include files will be put.
                        Default is <tooldir>/batching. Directory needs to
                        exist.

```

# WriteIDLIncludeFile
writes IDL include file for the aerocom-tools and writes the model list file to provide the model names, model years, and observational year.  
Help page:
```
jang@xvis-m4a:~/.../aerocom-tool-automation/WriteIDLIncludeFile$ ./WriteIDLIncludeFile.py -h
usage: WriteIDLIncludeFile.py [-h] [-o OBSNETWORK] [--plotregions PLOTREGIONS]
                              [--obsyear OBSYEAR] [-n] [-l] [--htapfilters]
                              variable model idloutfile listoutfile years

Write IDL include file and model list file for the aerocom-tools example:
WriteIDLIncludeFile.py od550gt1aer IASI_DLR.v5.2.All,IASI_DLR.v5.2.AN,IASI_DLR.v5.2.DN 
../../aerocom-tools/batching/CCI_IASI_od550gt1aer.pro 
../../aerocom-tools/batching/CCI_IASI_DLR.v5.2.txt
2007,2008,2009,2010,2011,2012,2013,2014,2015

positional arguments:
  variable              variable name to use; Only one variable usable
  model                 model names to use; can be a comma separated list; use OBSERVATIONS-ONLY for no model
  idloutfile            name of the IDL include file
  listoutfile           name of the modellist file
  years                 years to run; can be a comma separated list

optional arguments:
  -h, --help            show this help message and exit
 -o OBSNETWORK, --obsnetwork OBSNETWORK
                        observations network. Supported are AERONETSun2.0,
                        AERONETSunNRT, EBASMC, EAAQeRep, AeronetSunSDADaily.
                        If not used the standard obs network name from the
                        aerocom-tools will be used
  --plotregions PLOTREGIONS
                        plot regions for map based plots to use; can be a
                        comma separated list; e.g. WORLD,EUROPE. If not used a
                        standard set of regions will be used
  --obsyear OBSYEAR     observation years to run; use 9999 for climatology,
                        leave out for same as model year
  -n, --nosend          switch off webserver upload
  -l, --listvars        list the supported variables
```




# GetModelDir
Return the location of a model (model directory) on the file system.


# GetModelVars

Return the variables in a model directory

# GetModelYears

Return the years a model directory contains data for. Optionally this is limited to a certain variable

# GetNewFolder

Find new model directories. As a standard those new from the last two days are returned.

# ModAerocomMain
Modify aerocom_main.pro and IDL_includefile.pro so that the aerocom-tools can be run in a multiprocessing environment. 
 An ordinary user should not need to use this module independently. 