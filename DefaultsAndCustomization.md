###### [Back to hMRI home page](Home)

# Default parameters and customization of the toolbox 

The toolbox provides the user with a series of standard default acquisition and processing parameters.
These parameters will allow the user to run the toolbox for the most standard acquisition protocols without any further customization. However, customization is possible and necessary to open the toolbox usability to a wide range of protocols. Therefore, the default parameters can be customised to match the user's own site- or protocol-specific setup.
The parameters are described [below](#list-of-parameters) and can be found in the [```config```](../blob/master/config) directory.
Some parameters are meant to be easily and safely modified by any user, while others should only
be modified by advanced users.

## Content    

[ORGANIZATION OF THE DEFAULTS](#organization-of-the-defaults)    
[CUSTOMIZATION OF THE DEFAULTS](#customization-of-the-defaults)       
[LIST OF PARAMETERS](#list-of-parameters)    
[EXAMPLES](#examples)    

## Organization of the defaults

Defaults parameters provided by the toolbox are stored in the  [```config```](../blob/master/config) (root) directory of the toolbox.
These **standard default parameters** should never be modified. 
Template files to define local, **customized default parameters** are stored in the  [```config/local```](../blob/master/config/local) directory.
These template files can be modified appropriately and saved under a meaningful name to be loaded in the ```Configure toolbox``` module and used in the ```Create hMRI maps``` and ```Process hMRI maps``` modules.

Unlike the processing parameters, the acquisition parameters are retrieved from the input images 
if [metadata](MetadataLibrary) are available. Acquisision parameters specified in the defaults are only provided as a 
fallback solution when no metadata are available. Since acquisition parameters are more likely to vary 
from protocol to protocol, the use of metadata is strongly recommended (see [JSON metadata and DICOM import](MetadataLibrary)). For some non-product sequences though, metadata might not be retrievable and default acquisition parameters must be customized (see below).

During data processing, default parameters are stored in a global variable ```hmri_def``` and default values can be retrieved using [```hmri_get_defaults.m```](../blob/master/hmri_get_defaults.m).

## Customization of the defaults

The default parameters can be customised to match the user's own site- or protocol-specific setup.
Templates for customised default files are stored in the [```config/local```](../blob/master/config/local) directory 
and can be modified and saved with meaningful names by the user.
Note that some parameters should only be modified by advanced users 
who are aware of the underlying theory and implementation of the toolbox.
The user can refer to the [```hmri_local_defaults.m```](../blob/master/config/local/hmri_local_defaults.m) help where parameters are divided within 
basic parameters and advanced parameters, and to the [list](#list-of-parameters) below.

### Customize global parameters

The standard default parameters are defined in 
[```config/hmri_defaults.m```](../blob/master/config/hmri_defaults.m) and the corresponding template 
file for customization is [```config/local/hmri_local_defaults.m```](../blob/master/config/local/hmri_local_defaults.m).
Parameters defined in the template ```hmri_local_defaults.m``` are identical to the ones defined in ```hmri_defaults.m```. 

Make a copy of the template with a suffix that is meaningful (e.g. ```config/local/hmri_local_defaults_mystudy.m```) and modify it according to your needs and objectives. It is recommended to delete all unchanged entries and keep the modified parameters only, to improve readability (one can more easily see what parameters are specific to a given study or data processing).

In the SPM Batch GUI, select the ```Configure toolbox``` module first. It must be in first position before any other module from the hMRI toolbox. Select your customised default file. Standard defaults from ```hmri_defaults.m``` will be used except for the ones you modified, which will overwrite the standard ones. 

### Customize B1 mapping acquisition and processing parameters

B1 mapping and B1 bias correction parameters can be customized for three types of B1 bias correction methods:    
- 3D_AFI
- 3D_EPI
- UNICORT

The standard default parameters for B1 mapping acquisition are defined in 
[```config/hmri_b1_standard_defaults.m```](../blob/master/config/hmri_b1_standard_defaults.m) and the corresponding template file for customization is [```config/local/hmri_b1_local_defaults.m```](../blob/master/config/local/hmri_b1_local_defaults.m).
Parameters defined in the template ```hmri_b1_local_defaults.m``` are identical to the ones defined in ```hmri_b1_standard_defaults.m```. 

Make a copy of the template with a suffix that is meaningful (e.g. ```config/local/hmri_b1_local_defaults_myB1protocol.m```) and modify it according to your needs and objectives. It is recommended to delete all unchanged entries and keep the modified parameters only, to improve readability (one can more easily see what parameters are specific to the customized B1 protocol).

In the ```Create hMRI maps``` module of the SPM Batch GUI, select the ```B1 type```. If you choose 3D_AFI, 3D_EPI or UNICORT, you can additionally select a customised default file. Standard defaults from ```hmri_b1_standard_defaults.m``` will be used except for the ones you modified, which will overwrite the standard ones. 

## List of parameters

All parameters are stored as a global variable ```hmri_def``` which
is a structure containing the fields described below.

### Processing parameters (General)

### Processing parameters (Create hMRI maps)
 
### Acquisition parameters

## Examples

Below are provided two examples illustrating how the toolbox can be customized, croncretely.

### Customization of ```config/local/hmri_local_defaults.m```

In the following example, ...

### Customization of ```config/local/hmri_b1_local_defaults.m```

In the second example, ...
