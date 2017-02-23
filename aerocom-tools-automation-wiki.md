# Welcome to the aerocom-tool-automation wiki!

Please feel free to edit or make suggestions using the issue tracker.

## Scope
This wiki will describe the usage of the aerocom-automation-tools at Met Norway on the Met Norway infrastructure.

## What is the aerocom-tool-automation software?
It's a software to run the so called [aerocom-tools](https://github.com/metno/aerocom-tools), a system to produce the plots of the [aerocom phase 2 interface](http://aerocom.met.no/cgi-bin/AEROCOM/aerocom/surfobs_annualrs.pl). It's based on the proprietary software IDL.

## Installation
The aerocom-tools are mostly run on the Parallel Processing Infrastructure (PPI), (e.g. vis-m1, xvis-m4a, etc.). Because the institute has only 3 IDL licenses, it is only possible on the login nodes to start several instances of IDL in parallel.

### Prerequests
* Install the aerocom tools:  
    `git clone git@github.com:metno/aerocom-tools.git`
* load the IDL module

## Usage

