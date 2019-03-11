# Welcome to the aerocom-tool-automation wiki!

Please feel free to edit or make suggestions using the issue tracker.

## Scope
This wiki describes the usage of the aerocom-automation-tools at Met Norway on the Met Norway infrastructure.

## What is the aerocom-tool-automation software?
It's a python 3 based software to run the so called [aerocom-tools](https://github.com/metno/aerocom-tools), a system to produce the plots of the [aerocom phase 2 interface](http://aerocom.met.no/cgi-bin/AEROCOM/aerocom/surfobs_annualrs.pl). It's based on the proprietary software IDL.

## Where are the aerocom-automation-tools available:
The aerocom-automation-tools are available on the Met Norway xenial PPI machines (named xvis-m* as of February 2017). To use them you have to login to one of the login nodes and load the aerocom/aerocom-tools4all module:

* login to one of the PPI login nodes:  
```
ssh xvis-m3b
```
* load the aerocom/aerocom-tools4all module
```
module load aerocom/aerocom-tools4all
```
This will also load the modules ```aerocom/anaconda3-stable``` and ```aerocom-IDL/8.5.1```

In case you want to use the newer IDL version 8.7 please use the module aerocom/aerocom-tools4all-idl-8.7:
```
module load aerocom/aerocom-tools4all-idl-8.7
```
Please go on reading the [usage](https://github.com/metno/aerocom-tool-automation/wiki/Usage) page now.

