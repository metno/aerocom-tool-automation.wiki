The package aerocom-tool-automation consists of several programs that might also quite handy to use separately. They provide all a command line interface which is described below. They all provide a help page if you set the -h switch.  


Please note that there is one important difference to the aerocom-tools: **The automation software uses the variable names from the aerocom protocol (e.g. od550aer) and not those used by the aerocom-tools (e.g. OD550_AER).**

The most basic usage is to just start the aerocom-automation-tools for a single model. This is done using the main script aerocom-tool-automation.py.

# aerocom-tool-automation.py

To start the aerocom-automation-tools for e.g. the model **CAM4-Oslo.A2.CTRL** just type the following command into a shell on one of the PPI login machines:
```
aerocom-tool-automation.py CAM4-Oslo.A2.CTRL
```


There is also a help screen printed by running ```aerocom-tool-automation.py -h```:
```
usage: aerocom-tool-automation.py [-h] [--variable VARIABLE]
                                  [--modelyear MODELYEAR] [--obsyear OBSYEAR]
                                  [--tooldir TOOLDIR] [--nosend] [-p] [-v]
                                  [--script SCRIPT] [--debug]
                                  [--numcpu NUMCPU] [--idl IDL]
                                  [--outputdir OUTPUTDIR]
                                  [--obsnetwork OBSNETWORK] [--forecast]
                                  [--htapfilters] [--htapfiltersonly]
                                  [--aodtrends] [--plotdailyts] [--addsubvars]
                                  [--notimeseries]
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
                        out for all years; comma separated list; Use this to
                        limit the plotting of the OBSERVATION-ONLY model to
                        certain years.
  --obsyear OBSYEAR     observation years to run; use 9999 for climatology,
                        leave out for same as model year
  --tooldir TOOLDIR     set the directory of the aerocom-tools; if unset
                        /home/jang/data/aerocom-tools/ will be used
  --nosend              switch off webserver upload
  -p, --print           switch on idl include file name printing to stdout.
                        Might be useful for external programs
  -v, --verbose         switch on verbosity
  --script SCRIPT       script to start; defaults to
                        <tooldir>/StartScreenWithLogging.sh
  --debug               switch on debug mode: Do NOT start idl, just print
                        what would be done
  --numcpu NUMCPU       Number of Processes to start. Default is using 4.
  --idl IDL             location of the idl binary. Uses $IDL_DIR/bin/idl as
                        default
  --outputdir OUTPUTDIR
                        directory where the idl include files will be put.
                        Default is <tooldir>/batching/<user name>. Directory
                        needs to exist.
  --obsnetwork OBSNETWORK
                        OBERVATIONS-ONLY mode: run all variables for a certain
                        obs network; model mode: Run a variable with a non
                        standard obs network. Supported are AERONETSun2.0,
                        AERONETSunNRT, AeronetSDAV3L20Daily,
                        AeronetSunSDADaily, AeronetSunV3L15Daily,
                        AeronetSunV3L20Daily, EAAQeRep, EBASMC
  --forecast            forecast mode for CAMS; daily maps only, nothing else
  --htapfilters         also run the htap filters; model has to have 1x1
                        degree resolution at the moment
  --htapfiltersonly     only include the HTAP pixel based filters
  --aodtrends           run the AODTREND filters
                        AODTREND95TO12,AODTREND,AODTREND95
  --plotdailyts         also plot daily time series
  --addsubvars          add sub variables; works only for the variable
                        od550aer atm.
  --notimeseries        switch off time series plotting

```

You might want to continue with learning about the [helper programs](https://github.com/metno/aerocom-tool-automation/wiki/Helper-programs), the [log file analysis](https://github.com/metno/aerocom-tool-automation/wiki/log-file-analysis) page or the [example usage](https://github.com/metno/aerocom-tool-automation/wiki/Examples) page.

**Please note that the module aerocom/aerocom-tools4all brings its own version of the aerocom-tools. This is a shared environment where exactly the same jobs started by different users at the same time will influence each other**