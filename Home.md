# Welcome to the aerocom-tool-automation wiki!

Please feel free to edit or make suggestions using the issue tracker.

## Scope
This wiki describes the usage of the aerocom-automation-tools at Met Norway on the Met Norway infrastructure.

## What is the aerocom-tool-automation software?
It's a python 3 based software to run the so called [aerocom-tools](https://github.com/metno/aerocom-tools), a system to produce the plots of the [aerocom phase 2 interface](http://aerocom.met.no/cgi-bin/AEROCOM/aerocom/surfobs_annualrs.pl). It's based on the proprietary software IDL.

## Installation
The aerocom-tools are mostly run on the Parallel Processing Infrastructure (PPI), (e.g. vis-m1, xvis-m4a, etc.). Because the institute has only a very limited number of IDL licenses, it is only possible on the login nodes to start several instances of IDL in parallel.

### Prerequests
All these commands need to be run on one of the xenial PPI machines (named xvis-m* as of February 2017)
* login to one of the PPI login nodes:  
`ssh xvis-m4b`
* get the most recent version of the aerocom-tools in the directory aerocom-tools in your home directory type 
```
cd
git clone git@github.com:metno/aerocom-tools.git
```
* activate the IDL 8.3 environment:  
```
module load aerocom-IDL/8.3
```
* activate the aerocom python3 environment:  
    `module load aerocom/anaconda3-stable`   
If you know that you will use only this python version, you can put this line into your .bashrc.
* To clone the aerocom-automation-tools to the directory *aerocom-automation-tools* in your home directory, type  
    ```
cd
```
  
The next step will by default create a sub directory `aerocom-tool-automation`
* clone the aerocom-automation-tools:  
    ```
git clone git@github.com:metno/aerocom-tool-automation.git
```
* Run the installation script (not mandantory, but recommended)  
    ```
~/aerocom-tool-automation/install.sh
```
This script puts some symbolic links in `${HOME}/bin`.  
The directory will be created if it it does not exist. If you are using the standard .bashrc, `${HOME}/bin` will be added to your path when you login the next time.  

Please go on reading the [usage](https://github.com/metno/aerocom-tool-automation/wiki/Usage) page now.

