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
jang@xvis-m4a:~/data/aerocom-tool-automation$ aerocom-tool-automation.py -h
usage: aerocom-tool-automation.py [-h] [--variable VARIABLE]
                                  [--modelyear MODELYEAR] [--obsyear OBSYEAR]
                                  [--tooldir TOOLDIR] [--nosend] [-p] [-v]
                                  [--script SCRIPT] [--debug]
                                  [--numcpu NUMCPU] [--idl IDL]
                                  [--outputdir OUTPUTDIR]
                                  [--obsnetwork OBSNETWORK]
                                  model

aerocom-automation-tools Program to automate aerocom-tool plotting based on
just the model name

positional arguments:
  model                 model names to use; can be a comma separated list;use
                        OBSERVATIONS-ONLY for observations only

optional arguments:
  -h, --help            show this help message and exit
  --variable VARIABLE   Run only a list of variables. List has to be comma
                        seperated.
  --modelyear MODELYEAR
                        model years to run; use 9999 for climatology, leave
                        out for all years; comma separated list
  --obsyear OBSYEAR     observation years to run; use 9999 for climatology,
                        leave out for same as model year
  --tooldir TOOLDIR     set the directory of the aerocom-tools; if unset
                        ${HOME}/aerocom-tools/ will be used
  --nosend              switch off webserver upload
  -p, --print           switch on idl include file name printing to stdout.
                        Might be useful for external programs
  -v, --verbose         switch on verbosity
  --script SCRIPT       script to start; defaults to
                        <tooldir>/StartScreenWithLogging.sh
  --debug               switch on debug mode: Do NOT start idl, just print
                        what would be done
  --numcpu NUMCPU       Number of Processes to start. Default is using half of
                        the number of logical cores available.
  --idl IDL             location of the idl binary. Uses $IDL_DIR/bin/idl as
                        default
  --outputdir OUTPUTDIR
                        directory where the idl include files will be put.
                        Default is <tooldir>/batching. Directory needs to
                        exist.
  --obsnetwork OBSNETWORK
                        run all variables for a certain obs network; Supported
                        are AERONETSun2.0, AERONETSunNRT, AeronetSunSDADaily,
                        AeronetSunV3L15Daily, EAAQeRep, EBASMC

```

You might want to continue with learning about the [helper programs](https://github.com/metno/aerocom-tool-automation/wiki/Helper-programs) or the [log file analysis](https://github.com/metno/aerocom-tool-automation/wiki/log-file-analysis) page.