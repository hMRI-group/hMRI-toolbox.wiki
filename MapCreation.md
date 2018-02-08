###### [Back to hMRI home page](Home)

# Map creation

## Content
    
[INTRODUCTION](#introduction)    
[B1+ BIAS](#b1-bias)     
[RF SENSITIVITY BIAS](#rf-sensitivity-bias)      
[R2* ESTIMATION](#r2-estimation)     
[A MAPS AND PD CALCULATION](#a-maps-and-pd-calculation)     
[R1 and MT MAPS](#r1-and-mt-maps)     
[OUTPUT FILES](#output-files)       
[BATCH OPTIONS](#batch-options)   
[SETTING UP LOCAL DEFAULTS](#setting-up-local-defaults)   
[EXAMPLE](#example)     
[REFERENCES](#references)     

## Introduction

Tools to create quantitative and semi-quantitative R1, R2*, MT and PD maps.  

## B1+ bias 

Purpose...    
Various methods implemented...
Quantitative R1 and MT maps? see [[Weiskopf *et al.* 2013](MapCreation#references)].     

## RF sensitivity bias

Normalisation of the intensity across the brain, correcting for coil sensitivity effects, based on acquisition of separate body coil and head coil sensitivity maps.
 
## Imperfect RF spoiling correction

Corrects for residual transverse magnetization coherences that remain despite RF spoiling and result in deviations from the Ernst equation (ideal expected signal in a FLASH acquisition). Only a small subset of experimental parameters have been used and RF spoiling correction can only be applied if these correction factors are defined specifically for the acquisition protocol used. See [[Preibisch and Deichmann 2009](MapCreation#references)].

## R2* estimation

Ordinary least square (OLS) fit of R2* estimated from all echoes from all three contrasts instead of the PD-weighted image only. This increases the SNR in R2* maps. It is noted that it potentially mixes in additional MT and T1 contrast, as discussed in [[Weiskopf *et al.* 2014](MapCreation#references)].

## A maps and PD calculation

Methods used...
     
## R1 and MT maps

See [[Helms *et al.* 2008a](MapCreation#references)] and [[Helms *et al.* 2008b](MapCreation#references)].

## Output files

How are organised the output? What output files shall I expect according to a given acquisition and processing parameter set? Cleanup option...

## Batch options

Help on batch options is automatically generated from the toolbox config files. The information is collected in the [HELP](HelpScripts#create-maps) section of the wiki.

## Setting up local defaults

Since acquisition parameters as well as processing parameters can be site- and scanner-dependent, the defaults must be customizable. This topic is extensively described in section [[Default parameters and customization of the toolbox](https://github.molgen.mpg.de/hMRI-group/Toolbox/wiki/DefaultsAndCustomization)]. 

## Example

Full example on demo dataset, with screen shots of the outputs...
  
## References

- Preibisch and Deichmann, MRM 61:125-135 (2009)
- Weiskopf et al. Front. Neurosci. 2014 DOI: 10.3389/fnins.2014.00278 
- Helms et al., Magnetic Resonance in Medicine 60:1396–1407 (2008)
- Helms et al., Magnetic Resonance in Medicine 59:667–672 (2008)
- Weiskopf et al., Front. Neurosci. 2013, doi: 10.3389/fnins.2013.00095 


[hmri-defaults]: ../blob/master/config/hmri_defaults.m
[hmri-defaults-local]: ../blob/master/config/local/hmri_defaults_local.m
[hmri-get-defaults]: ../blob/master/hmri_get_defaults.m