###### [Back to hMRI home page](Home)

# Get started 

Before using the hMRI toolbox, please read the [README.md](../blob/master/README.md) and [LICENSE](../blob/master/LICENSE) files.

## Content    

[SOFTWARE REQUIREMENTS](#software-requirements)     
[INSTALL THE TOOLBOX](#install-the-toolbox)     
[DOWNLOAD DATASET & PROTOCOL EXAMPLES](#download-dataset--protocol-examples)      
[TUTORIAL](#tutorial)     
[KNOWN ISSUES](#known-issues)     
 
## Software requirements

### Matlab 

You'll need Matlab to run the hMRI toolbox. Matlab versions from release R2012b (MATLAB 8.0) and more recent ones have been used to develop and test the software. Earlier versions are not supported.

### SPM

The hMRI toolbox relies on SPM functionalities and has been developed based on [SPM12 (version 12.3 - r6906)](http://www.fil.ion.ucl.ac.uk/spm/software/spm12/). It is recommended to have the latest release of SPM at hand [(see new version 12.4 - r7219)](http://www.fil.ion.ucl.ac.uk/spm/software/spm12/), and make sure you added the SPM root directory to your Matlab Path.

## Install the toolbox

It is recommended to clone the hMRI-Toolbox repository and keep your version regularly up-to-date. A simple way to do so is decribed below. See the [git documentation pages](https://git-scm.com/doc) to get started with git if you are new to it.

### Clone the repository

The following command (git command line) will create an hMRI-Toolbox directory in the current directory and clone 
the toolbox repository within that directory:     
```git clone https://github.molgen.mpg.de/hMRI-group/Toolbox.git hMRI-Toolbox```

### Redirection script

- Create *(empty)* directory ```hMRI``` into ```<path-to-your-spm>/toolbox```    
- Copy ```hMRI-Toolbox/install/tbx_cfg_hmri_redirect.m``` into ```<path-to-your-spm>/toolbox/hMRI```
- Add the path to the hMRI-Toolbox directory (full implementation of the hMRI-Toolbox) to your Matlab Path.

### Very first test

- Start Matlab and the SPM (fMRI) user interface: ```spm fmri```,
- Start the Batch GUI (Batch button in the SPM Menu). 
- Check whether you can access the hMRI toolbox: ```SPM > Tools > hMRI Tools```

## Download dataset & protocol examples

A full dataset is available for [download][hMRI-dataset-zip-to-download], as well as several protocols containing all acquisition parameters. The following section makes use of this dataset.

## Tutorial

This tutorial is based on the hMRI demo dataset available [here][hMRI-dataset-zip-to-download]. Examples can also be found in the [`hMRI/examples`](../blob/examples/examples) directory (on the [`examples`](../blob/examples) branch of the hMRI repository). 

#### LIST OF AVAILABLE EXAMPLES:    
- [Map creation step-by-step example](MapCreation#example)
- [Toolbox configuration and customization examples](DefaultsAndCustomization#examples)


## Known issues

Below are listed common issues experienced by users when installing and first running the toolbox. If you face issues that are not listed here, please report them [here](https://github.molgen.mpg.de/VBQ-toolbox-group/hMRI-Toolbox/issues) or via the mailing list (HMRI-TOOLBOX@JISCMAIL.AC.UK).

**Invalid MEX file under MacOS**    
The compiled ```spm_jsonread.mexmaci64``` file is unfortunately version-dependent (including Matlab, compiler and Mac OS versions)! Therefore, you might need to recompile the mex file before using it.     
Here is how to proceed:     
- in Matlab, change directory to ```/hMRI-Toolbox/spm12/src```
- run ```mex spm_jsonread.c jsmn.c -DJSMN_PARENT_LINKS```    
- copy the created spm_jsonread.mexmaci64 file from ```/hMRI-Toolbox/spm12/src``` to ```/hMRI-Toolbox/spm12``` (overwriting the existing one).



[hMRI-dataset-zip-to-download]: HmriDemoDataset