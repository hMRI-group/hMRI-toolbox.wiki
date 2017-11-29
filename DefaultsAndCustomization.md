###### [Back to hMRI home page](Home)

# Default parameters and customization of the toolbox 

The toolbox provides the user with a series of standard default acquisition and processing parameters.
These parameters are described here and can be found in the [```config```](../blob/master/config) directory.
The default parameters can be customised to match the user's own site- or protocol-specific setup.
Some parameters are meant to be easily and safely modified by any user, while others should only
be modified by advanced users.

## Content    

[ORGANIZATION OF THE DEFAULTS](#organization-of-the-defaults)    
[CUSTOMIZATION OF THE DEFAULTS](#customization-of-the-defaults)       
[LIST OF PARAMETERS](#list-of-parameters)    

## Organization of the defaults

Defaults parameters provided by the toolbox are stored in the  [```config```](../blob/master/config) (root) directory of the toolbox.
These **standard default parameters** should never be modified. 
Template files to define local, **customized default parameters** are stored in the  [```config/local```](../blob/master/config/local) directory.
These template files can be modified appropriately and saved under a meaningful name to be used in the ```Create hMRI maps``` and ```Process hMRI maps``` modules.

Unlike the processing parameters, the acquisition parameters are retrieved from the input images 
if metadata are available. Acquisision parameters specified in the defaults are only provided as a 
fallback solution when no metadata are available. Since acquisition parameters are more likely to vary 
from protocol to protocol, the use of metadata is strongly recommended (see [JSON metadata and DICOM import](MetadataLibrary)). For some non-product sequences though, metadata might not be retrievable and default acquisition parameters must be customized (see below).

## Customization of the defaults

The default parameters can be customised to match the user's own site- or protocol-specific setup.
Templates for customised default files are stored in the [```config/local```](../blob/master/config/local) directory 
and can be modified and saved with meaningful name by the user.
Note that some parameters should only be modified by advanced users 
who are aware of the underlying theory and implementation of the toolbox.
The user can refer to the [```hmri_local_defaults.m```](../blob/master/config/local/hmri_local_defaults.m) help where parameters are divided within 
basic parameters and advanced parameters.

The ```Configure toolbox``` module allows the user to select either standard or customised defaults 
to be used in the subsequent modules.

## List of parameters

### Processing parameters (General)

### Processing parameters (Create hMRI maps)
 
### Acquisition parameters

