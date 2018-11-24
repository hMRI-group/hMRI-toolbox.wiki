# hMRI-Toolbox - Wiki

The hMRI toolbox is an open-source toolbox that incorporates all the necessary processing tools to obtain quantitative MRI (qMRI) maps (R1, PD, MT and R2*) following the MPM approach ([Weiskopf *et al.* 2008 & 2013](References)). The spatial processing implementation of the toolbox relies on the voxel-based quantification (VBQ) approach developed by [Draganski *et al.* 2011](References) to preserve the quantitative nature of qMRI maps during processing. 

The toolbox is embedded in the [SPM framework](http://www.fil.ion.ucl.ac.uk/spm/software/spm12/), profiting from the highly accurate spatial registration in common space and the variety of established statistical inference schemes. 

The flexible and modular nature of the toolbox makes it usable for a **wide range of data types**, from the full MPM protocol to subsets of it, including e.g. single contrast echo trains for mapping R2* or variable flip angle data for R1 and PD mapping using multi-echo or single-echo data. The spatial processing part of the toolbox can be applied to **any set of rotationally-invariant qMRI maps**, including diffusion MRI scalar parameter maps as well as the standard (R1, PD, MT and R2*) MPM maps.

For a reference on the scientific background, methods and concepts please use this [pre-print manuscript](http://dx.doi.org/10.20347/WIAS.PREPRINT.2527) and cite that when publishing results compiled with the hMRI-toolbox (until it gets officially peer-reviewed and published).

## About the wiki

This wiki is a collection of documentation and information about using the hMRI-Toolbox. It is 
an on-going project that will be updated regularly. 

*Please do not print these pages. This online Wiki is meant to be browsed online!!* 

## Contents

**[GET STARTED](GetStarted)**    
Instructions to install the toolbox, examples for setting up the acquisition protocol. 

**[TOOLBOX DEVELOPMENT](DevelopmentGuidelines)**    
Description of the development process and guidelines for developers. 

**[JSON METADATA AND DICOM IMPORT](MetadataLibrary)**     
DICOM to NIFTI conversion retrieving the whole DICOM header, tools for metadata handling (get, set and search tools), to keep track of acquisition and processing parameters at each step of the process.
     
**[AUTO-REORIENT](AutoReorient)**     
A simple tool to reorient all images towards the MNI space prior to map creation and data processing. 

**[MAP CREATION](MapCreation)**     
Tools to create quantitative and semi-quantitative R1, R2*, MT and PD maps.  
    
**[PROCESSING](Processing)**     
Spatial and statistical processing of the quantitative and semi-quantitative maps.      

**[DEFAULTS & CUSTOMIZATION](DefaultsAndCustomization)**     
Description of the default acquisition and processing parameters provided with the toolbox, 
how to customise them and when!

**[TIPS & TRICKS FOR PROCESSING AND DEBUGGING](DebugMetadataAndLogFiles)**      
Description of the tools available to automatise data processing and control results quality.
Guidelines and good practices to make sure your data are processed as expected, with the help of information stored in the metadata associated to the images & maps and in the parameters and messages log files. 

**[DEVELOP & CONTRIBUTE](Contribute)**        
Contributing to the hMRI-toolbox can be done in many ways and at many levels, from users to experienced developers, from using the mailing list to implement a new feature. 

**[RELEASES & VERSIONING](Releases)**        
Information about the release process, the existing releases and related changes.

**[DEMO DATASET](HmriDemoDataset)**     
A demo dataset is available for download and used in the tutorial and examples.

**[HELP](HelpScripts)**     
A list of help information from each and every script in the toolbox.

**[REFERENCES](References)**      
Bibliographical references of interest for the hMRI toolbox.

**[CONTACT](Contact)**      
For bug reporting...
