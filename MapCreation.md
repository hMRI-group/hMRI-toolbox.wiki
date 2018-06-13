###### [Back to hMRI home page](Home)

# Map creation

## Content
    
[INTRODUCTION](#introduction)    
[B1+ BIAS](#b1-transmit-bias-correction)     
[RF SENSITIVITY BIAS](#rf-sensitivity-bias)      
[R2* ESTIMATION](#r2-estimation)     
[A MAPS AND PD CALCULATION](#a-maps-and-pd-calculation)     
[R1 and MT MAPS](#r1-and-mt-maps)     
[OUTPUT FILES](#output-files)       
[BATCH OPTIONS](#batch-options)   
[SETTING UP LOCAL DEFAULTS](#setting-up-local-defaults)   
[EXAMPLE](#example)     

## Introduction

The `Create hMRI maps` module computes quantitative as well as semi-quantitative estimates of R2*, R1, PD and MT from unprocessed multi-echo T1-, PD- and MT-weighted RF-spoiled gradient echo acquisitions ([Helms2008](References); [Helms2008a](References); [Weiskopf2013](References); [Weiskopf2014](References)). The Map creation module corrects the qMRI estimates for spatial [receive](#rf-sensitivity-bias) and [transmit](#b1-transmit-bias-correction) ﬁeld inhomogeneities based on additional reference data, if available ([Lutti2010](References); [Lutti2012](References); [Papp2016](References)) or using image processing methods ([Weiskopf2013](References); [Weiskopf2011](References)).


## B1 (transmit) bias correction

The map creation module includes the determination of B1 transmit bias field maps 
(*f_T* expressed in p.u. of the nominal flip angle) for transmit bias correction 
of the quantitative data. Several methods are implemented. Depending on the choice of the 
specific method the GUI requires the user to provide adequate input files, which are described below. 
For details of the implemented methods we refer the reader to the respective original publications.

### 3D_EPI
            
*EPI spin-echo (SE)/stimulated-echo (STE) method ([Lutti2010](References), [Lutti2012](References)).*
            
            All consecutive pairs of SE/STE images corresponding 
            to the different flip angle nominal values of the SE/STE RF pulses must be loaded as **B1 input**. 
            B0 field mapping images must also be provided for the correction of distortions in the EPI images. 
            Both magnitude images and the pre-subtracted phase image must be selected, in that order, as \texttt{B0 input}.

   \item \colorbox{shadecolor}{\texttt{3D\_AFI}}
    
            \textit{Actual Flip Angle Imaging (AFI) method \parencite{Yarnykh2007}.}
            
            A pair of magnitude images acquired with two different repetition times ($T\!R$) must be loaded  
            as \texttt{B1 input}. The \texttt{hMRI}-toolbox then calculates the B1 transmit bias field map as described in \cite{Yarnykh2007}. 

   \item \colorbox{shadecolor}{\texttt{tfl\_b1\_map}}
    
            \textit{TFL B1 mapping \parencite{Chung2010}. }
            
            For this method, the batch interface requires a pair of images (one anatomical image 
            and one flip angle map, in that order) from a service sequence by Siemens (version available 
            from VE11 on) 
            based on a turbo flash (TFL) sequence with and without a pre-saturation pulse \parencite{Chung2010}. 
            The flip angle map used as input contains the measured flip angle multiplied by 10. After rescaling (p.u.) 
            and smoothing, the output $f_T(x)$ map is ready to be used for B1 transmit bias correction.

   \item \colorbox{shadecolor}{\texttt{rf\_map}}
   
            The batch interface requires a pair of images (one anatomical image and one 
            pre-processed B1 map, in that order) from a service sequence by Siemens (Erlangen, Germany) 
            based on the acquisition of a spin-echo/stimulated echo as used for method \texttt{3D\_EPI} above 
            \parencite{Lutti2010, Lutti2012}. Rescaling of the input B1 map (a.u.) is applied to generate a 
            $f_T$ map (p.u.) suitable for B1 transmit bias correction.
% Furthermore, the pre-processed B1 map is rescaled using \[FA=\frac{(M-2048) \cdot 180}{2048} \cdot\frac{100}{90}\] 
% where $FA$ is the actual flip angle and $M$ the mean image intensity and the factor $100/90$ scales the 
% map to percent units of the nominal flip angle of $90\degree$ set in the acquisition sequence. 

   \item \colorbox{shadecolor}{\texttt{pre-processed B1}}
   
            Any B1 transmit bias field map precalculated using one of the above methods or another method can be used as pre-processed 
			\texttt{B1 input}.
	    	The user must select one anatomical reference (for coregistration) and one B1 map (in p.u.), in that order. 
			The anatomical reference is typically a magnitude image from the B1 mapping dataset, 
			and must be in the same space as the B1 transmit bias field map.

   \item \colorbox{shadecolor}{\texttt{UNICORT}}
   
             \textit{Data driven estimation of the B1 transmit bias field map using the UNICORT approach \parencite{Weiskopf2011}.}
             
             If none of the above mentioned methods applies because no appropriate B1 transmit bias field mapping data were acquired, 
             the UNICORT option is recommended to remove the transmit 
             field bias in the $R_1$ map and estimate the B1 transmit bias field map from the qMRI data. UNICORT may need 
             tuning to the specific RF transmit coil used as it was developed and optimised for Siemens Trio.

   \item \colorbox{shadecolor}{\texttt{no\_B1\_correction}}
            
            With this option, no correction for transmit inhomogeneities is applied, i.e., $f_T \equiv 1$.

\end{enumerate}

For each B1 mapping protocol (1-4), one \texttt{*\_B1map} (in p.u.) and one \texttt{*\_B1ref} (for anatomical reference) files are created 
and saved in the \url{Results/Supplementary} directory. The output images are associated with JSON metadata including 
the type of B1 map processed and the processing parameters. For UNICORT, only the B1map in p.u. is created 
(in the same space as the qMRI maps) with no 
anatomical reference. For pre-processed B1 transmit bias field maps provided by the user, the input files are not renamed to match the 
naming convention above. Default acquisition and processing parameters for the UNICORT, 3D\_EPI and 3D\_AFI methods can be customised at this point by providing the module with a customised configuration file 
(see also Section~\ref{sec:configure} and the \href{https://github.molgen.mpg.de/hMRI-group/Toolbox/wiki}{\texttt{hMRI} Wiki pages} for guidelines). 
Except for UNICORT, where the B1 transmit bias field directly derived from the qMRI data, and the \texttt{no\_B1\_correction} option, 
where no anatomical reference is given,
the \texttt{hMRI}-toolbox co-registers the anatomical image with the multi-echo RF-spoiled gradient echo data before applying the B1 transmit bias correction.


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

Since acquisition parameters as well as processing parameters can be site- and scanner-dependent, the defaults must be customizable. This topic is extensively described in section ["Default parameters and customization of the toolbox"](https://github.molgen.mpg.de/hMRI-group/Toolbox/wiki/DefaultsAndCustomization). 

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