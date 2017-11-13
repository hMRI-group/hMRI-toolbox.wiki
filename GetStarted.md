# Get started 

## Content    

[SOFTWARE REQUIREMENTS](#software-requirements)     
[INSTALL THE TOOLBOX](#install-the-toolbox)     
[TUTORIAL](#tutorial)     
[KNOWN ISSUES](#known-issues)     
 
## Software requirements

### Matlab 

### SPM

SPM12 has been used to test the toolbox. It is recommended to have the last release of SPM12 at hand, and make sure you added the SPM12 root directory to your Matlab Path.

## Install the toolbox

It is recommended to clone the hMRI-Toolbox repository and keep your version regularly up-to-date. A simple way to do so is decribed below.

### Clone the repository

```git clone .../hMRi-Toolbox.git```

### Redirection script

- Create *(empty)* directory ```hMRI``` into ```<path-to-your-spm>/toolbox```    
- Copy ```hMRI-Toolbox/install/tbx_cfg_hmri_redirect.m``` into ```<path-to-your-spm>/toolbox/hMRI```
- Add the path to the full implementation of the hMRI-Toolbox to your Matlab Path.

### Very first test

- Start Matlab and the SPM (fMRI) user interface,
- start the Batch GUI (Batch button in the SPM Menu). 
- check whether you can access the hMRI toolbox: ```SPM>Tools>hMRI Tools```

## Tutorial

This tutorial takes you through every step to process the demo data set provided with the toolbox.

## Known issues

Below are listed common issues experienced by users when installing and first running the toolbox. If you face issues that are not listed here, please report them [here](https://github.molgen.mpg.de/VBQ-toolbox-group/hMRI-Toolbox/issues).

**Invalid MEX file under MacOS**    
The compiled ```spm_jsonread.mexmaci64``` file is unfortunately version-dependent (including Matlab, compiler and Mac OS versions)! Therefore, you might need to recompile the mex file before using it.     
Here is how to proceed:     
- in Matlab, change directory to ```/hMRI/spm12/src```
- run ```mex spm_jsonread.c jsmn.c -DJSMN_PARENT_LINKS```    
- copy the created spm_jsonread.mexmaci64 file from ```/hMRI/spm12/src``` to ```/hMRI/spm12``` (overwriting the existing one).



