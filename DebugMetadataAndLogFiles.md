###### [Back to hMRI home page](Home)

# Debug tips & tricks

## Content
    
[METADATA](#metadata)    
[PROCESSING PARAMETER LOG FILES](#processing-parameter-log-files)     
[PROCESSING MESSAGE LOG FILES](#processing-message-log-files)          

## Metadata

If the DICOM to NIfTI conversion was done either using the SPM12 `DICOM Import` tool with the 'Export metadata' option enabled (available since SPM12.4 r7219) or the `DICOM Import` tool from the hMRI toolbox, the whole DICOM header is stored as a JSON file along the nifti volume (same file name, *.json and *.nii extensions respectively). THe SPM12.4 implementation is based on the HMRI toolbox.

For a full description of the metadata, refer to the [Metadata Library](MetadataLibrary) page.

Several tools and scripts are available to handle the metadata in order to set, get and search parameters and information stored. Refer to the full description of these scripts in the corresponding section of the Metadata Library ([here](MetadataLibrary#how-to-retrieve-specific-parameters-from-the-json-metadata)).

The metadata can be used for several purposes:     
- protocol consistency: when reviewing the data before processing, check all data sets have been acquired with identical acquisition parameters (or a critical subset of them). the same acquisition parameters (within control consist during data processing (

## Processing parameter log files

## Processing message log files

*TEMPORARY NOTE (June 2018): the MsgLog option is currently under development. It will be available from the hMRI toolbox git repository by the end of the summer (as the latest).*

### General purpose

To be able to review and keep track of info, warnings and other messages coming up during processing of the data, all messages are logged using the `hmri_log.m` script. 

### Default settings 

By default, all messages are both logged to the Matlab Command Window and into a `hMRI_LogFile.log` (saved in the current directory). The latter can be more specifically customized (see further below). Additionally the warning and info messages that need more careful attention can be logged in a pop-up window, preventing the code to carry on running until acknowledged. The pop-up option is also enabled by default, and can be disabled via the Configure toolbox module. 

### Tips & tricks

Always carefully review the warning messages. Some of them may be expected. Others may be more relevant and point you towards some error in the processing parameters used. For example, if no metadata are available, this will be flagged up as a warning. If this is the case, you'd better check whether the processing parameters listed (either in the pop-up warning, processing message log files or [processing parameter log files](#processing-parameter-log-files) correspond to the data and acquisition parameters given as input.

It is recommended to leave the pop-up option enabled when piloting the data processing (single subject) to read through and acknowledge every message and make sure everything is set up properly before running the processing on a whole
group of subjects. 