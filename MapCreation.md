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
[TUTORIAL](#tutorial)     

## Introduction

Tools to create quantitative and semi-quantitative R1, R2*, MT and PD maps.  

## B1+ bias 

Purpose...    
Various methods implemented...
Quantitative R1 and MT maps? see [[Weiskopf *et al.* 2013](References)].     

## RF sensitivity bias

Normalisation of the intensity across the brain, correcting for coil sensitivity effects, based on acquisition of separate body coil and head coil sensitivity maps.
 
## Imperfect RF spoiling correction

Corrects for residual transverse magnetization coherences that remain despite RF spoiling and result in deviations from the Ernst equation (ideal expected signal in a FLASH acquisition). Only a small subset of experimental parameters have been used and RF spoiling correction can only be applied if these correction factors are defined specifically for the acquisition protocol used. See [[Preibisch and Deichmann 2009](References)].

## R2* estimation

Ordinary least square (OLS) fit of R2* estimated from all echoes from all three contrasts instead of the PD-weighted image only. This increases the SNR in R2* maps. It is noted that it potentially mixes in additional MT and T1 contrast, as discussed in [[Weiskopf *et al.* 2014](References)].

## A maps and PD calculation

Methods used...
     
## R1 and MT maps

See [[Helms *et al.* 2008a](References)] and [[Helms *et al.* 2008b](References)].

## Output files

How are organised the output? What output files shall I expect according to a given acquisition and processing parameter set? Cleanup option...

## Batch options

Help on batch options is automatically generated from the toolbox config files. The information is collected in the [HELP](HelpScripts#create-maps) section of the wiki.

## Setting up local defaults

Since acquisition parameters as well as processing parameters can be site- and scanner-dependent, the defaults must be customizable. This topic is extensively described in section [[Default parameters and customization of the toolbox](https://github.molgen.mpg.de/hMRI-group/Toolbox/wiki/DefaultsAndCustomization)]. 

## Example

This example will take you step-by-step through the processing (map creation part) of the hMRI demo dataset available [here][hMRI-dataset-zip-to-download]. Unless specified, default settings should be left unchanged.

#### STEPS TO SET UP AND RUN THE MAP CREATION MODULE

1. Download and unzip the hMRI demo dataset within a `data` directory on your hard drive.
1. Create a `derivative` directory to store processing results.
1. Start SPM (`spm fmri`) and open the Batch GUI (`Batch` button in the SPM Menu window).
1. Go to `SPM` > `Tools` > `hMRI Tools` > `Create hMRI maps` (Batch GUI).
1. In `Output choice`, select `Output directory` and specify the newly created `derivative` directory as output directory.
1. In `B1 bias correction` > `B1 input`, select all the volumes found in `mfc_seste_b1map_v1e_0004` (keep alphabetical order).
1. In `B1 bias correction` > `B0 input`, select all the volumes found in `gre_field_mapping_1acq_rl_0005` and gre_field_mapping_1acq_rl_0006 (in that order).
1. In `Multiparameter input images` > `MT images`, select all the volumes found in `mtw_mfc_3dflash_v1i_R4_0012` (keep alphabetical order).
1. In `Multiparameter input images` > `PD images`, select all the volumes found in `pdw_mfc_3dflash_v1i_R4_0009` (keep alphabetical order).
1. In `Multiparameter input images` > `T1 images`, select all the volumes found in `t1w_mfc_3dflash_v1i_R4_0015` (keep alphabetical order).
1. Save and run the batch.

#### RESULTS DESCRIPTION

The four maps generated (MT, PT, R2s and R1) will be found in `derivative/Results`. These maps a the relevant ones for statistical analysis (see section on [Map Processing](Processing)). In `derivative/Results/Supplementary` are stored the processing parameters and various additional images. Given the strong inter-scan motion factor in the dataset (see details [here](HmriDemoDataset)), some maps are strongly artefacted.

#### ALTERNATIVE PROCESSING - MORE ROBUST RF SENSITIVITY BIAS CORRECTION

By default (as used in the above step-by-step description), when no RF sensitivity data are available, Unified Segmentation is used to estimate the Bias Field related to the receiver field profile. If RF sensitivity data are available (as is the case in the hMRI demo dataset), a more robust and especially more motion-insensitive correction can be applied. The following steps are to be taken in addition to the ones decribed above:

- In `RF sensitivity bias correction`, select `Per contrast`. This indicates that one RF sensitivity dataset has been acquired per contrast, i.e. for each of the MTw, PDw and T1w series. One separate RF sensitivity dataset will be required for each contrast. With such data, the corresponding RF sensitivity data will better account for inter-scan movements of the subject, making the RF sensitivity bias correction more robust to such movements. 
- In `RF sensitivity bias correction` > `Per contrast` > `RF sensitivity maps for MTw images`, select the volumes found in `mfc_smaps_v1a_Array_0010` and `mfc_smaps_v1a_QBC_0011` (in that order). 
- In `RF sensitivity bias correction` > `Per contrast` > `RF sensitivity maps for PDw images`, select the volumes found in `mfc_smaps_v1a_Array_0007` and `mfc_smaps_v1a_QBC_0008` (in that order). 
- In `RF sensitivity bias correction` > `Per contrast` > `RF sensitivity maps for T1w images`, select the volumes found in `mfc_smaps_v1a_Array_0013` and `mfc_smaps_v1a_QBC_0014` (in that order). 
- Save and run the batch.

#### *BETTER* RESULTS DESCRIPTION

Thanks to the per-contrast RF sensitivity maps used for RF sensitivity bias correction, motion artefacts observed previously are strongly reduced.

[hmri-defaults]: ../blob/master/config/hmri_defaults.m
[hmri-defaults-local]: ../blob/master/config/local/hmri_defaults_local.m
[hmri-get-defaults]: ../blob/master/hmri_get_defaults.m
[hMRI-dataset-zip-to-download]: HmriDemoDataset