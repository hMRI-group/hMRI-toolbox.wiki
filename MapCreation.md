# Map creation

## Content
    
[INTRODUCTION](#introduction)    
[B1+ BIAS](#b1-bias)     
[RF SENSITIVITY BIAS](#rf-sensitivity-bias)      
[R2* ESTIMATION](#r2-estimation)     
[A MAPS AND PD CALCULATION](#a-maps-and-pd-calculation)     
[R1 and MT MAPS](#r1-and-mt-maps)     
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

## Batch options

Help on batch options is automatically generated from the toolbox config files. The information is collected in the [HELP](HelpScripts#create-maps) section of the wiki.

## Setting up local defaults

Global default parameters are provided in [```hmri_defaults.m```][hmri-defaults] and can be easily retrieved using [```hmri_get_defaults.m```][hmri-get-defaults]. These parameters include acquisition and processing parameters. The acquisition parameters are used throughout the toolbox to determine correction factors and other acquisition-dependent processing parameters. When [metadata](MetadataLibrary) are available alongside the processed images, acquisition parameters can readily be retrieved. However, metadata are not always available. In these cases, defaults are use as a fall-back to collect the necessary parameters. Note that the use of metadata is strongly recommended. 

Since acquisition parameters as well as processing parameters can be site- and scanner-dependent, the defaults must be customizable. Therefore, [```hmri_defaults_local.m```][hmri-defaults-local] has been created to set the site-specific defaults which are used by the hMRI toolbox. Customized processing parameters can be defined, overwriting defaults from [```hmri_defaults```][hmri-defaults]. Acquisition protocols can also be specified as a fallback solution when no metadata are available. [```hmri_defaults_local.m```][hmri-defaults-local] can be conveniently modified by the users to fit local settings without modifying the global defaults (which is NOT recommended!!). 

An example is provided in [```hmri_defaults_local```][hmri-defaults-local], showing how to customize the defaults and B1 type options.  



## Example

Full example on demo dataset, with screen shots of the outputs...
  
## References

- Preibisch and Deichmann, MRM 61:125-135 (2009)
- Weiskopf et al. Front. Neurosci. 2014 DOI: 10.3389/fnins.2014.00278 
- Helms et al., Magnetic Resonance in Medicine 60:1396–1407 (2008)
- Helms et al., Magnetic Resonance in Medicine 59:667–672 (2008)
- Weiskopf et al., Front. Neurosci. 2013, doi: 10.3389/fnins.2013.00095 


[hmri-defaults]: https://github.molgen.mpg.de/ebalteau/hMRI-Toolbox/blob/master/hmri_defaults.m
[hmri-defaults-local]: https://github.molgen.mpg.de/ebalteau/hMRI-Toolbox/blob/master/hmri_defaults_local.m
[hmri-get-defaults]: https://github.molgen.mpg.de/ebalteau/hMRI-Toolbox/blob/master/hmri_get_defaults.m