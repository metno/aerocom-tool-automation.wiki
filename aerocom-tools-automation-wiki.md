# Welcome to the aerocom-tool-automation wiki!

Please feel free to edit or make suggestions using the issue tracker.

## Scope
This wiki describes the usage of the aerocom-automation-tools at Met Norway on the Met Norway infrastructure.

## What is the aerocom-tool-automation software?
It's a python 3 based software to run the so called [aerocom-tools](https://github.com/metno/aerocom-tools), a system to produce the plots of the [aerocom phase 2 interface](http://aerocom.met.no/cgi-bin/AEROCOM/aerocom/surfobs_annualrs.pl). It's based on the proprietary software IDL.

## Installation
The aerocom-tools are mostly run on the Parallel Processing Infrastructure (PPI), (e.g. vis-m1, xvis-m4a, etc.). Because the institute has only 3 IDL licenses, it is only possible on the login nodes to start several instances of IDL in parallel.

### Prerequests
All these commands need to be run on one of the xenial PPI machines (named xvis-m* as of February 2017)
* login to one of the PPI login nodes:  
`ssh xvis-m4b`  
* activate the aerocom python3 environment:  
    `module load aerocom/anaconda3-stable`   
If you know that you will use only this python version, you can put this line into your .bashrc.
* create a directory where the aerocom-automation-tools will be cloned to 
E.g.  
```
    mkdir source    
    cd source
```  
The next step will by default create a sub directory `aerocom-tool-automation`
* clone the aerocom-automation-tools:  
    `git@github.com:metno/aerocom-tool-automation.git`
* Run the installation script (not mandantory)
```
cd source/aerocom-tool-automation
./install.sh
```

## Usage

