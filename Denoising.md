The purpose of this module is implement different types of methods to denoise raw/processed MRI images.  On the batch GUI different methods can be accessed by choosing the method under `Denoising method for raw/processed images`. We give a description below for each available method.

# LCPCA-Denoising

## Description

This module implements the Lcpca denoising:

Bazin, et al. (2019) "Denoising High-Field Multi-Dimensional MRI With Local
Complex PCA", Front. Neurosci. doi:10.3389/fnins.2019.01066

The Java module for this denoising method was originally written by Pilou Bazin. In the denoising module, we implement a Java-Matlab interface together with the pre-compiled .jar files which makes it possible to run the Lcpca denoising in the Matlab environment, in the setting of hMRI-toolbox with both magnitude and phase (optional) images. In the `Example Test Images` section below, we offer a selection of example original-denoised images to illustrate that Gaussian noise was removed and Java-Matlab interface is working.

## Notes to read before runnning

This is not a big concern for magnitude-only data but for magnitude-phase data, you might need to increase the Java heap memory. In our case, for our data, ~10GB was enough, perhaps even less is enough but we did not check this.  Please set an appropriate Java heap memory size depending on your data set, if you do not want to bother about this, maybe set a high number.

The module has pretty much all the functionalities that the other modules possess currently: 

- Creation of Results and Supplementary directories (supplementary directory contains the logs, processing paramameters, local dimension and residual maps). Results contains the denoised images and metadata sidecar json files.

- Creation of warnings-errors in case minimum requirements are not met and there are missing inputs.

- Extended metadata writing to the resulting denoised images that carries the denoising parameters.

- Including in the resulting images the acquisition parameters (if available) so that the denoised images can be fed back to the toolbox through dependencies.

## Matlabbatch GUI input parameters

1. **Magnitude input(required)**

2. **Phase input(optional)**

3. **Processing parameters**

4. **Standard deviation cut off**

5. **Neighborhood size**

### Example Test Images

What is most important in these examples is what is removed and whether or not it is the Gaussian noise. As seen in the histograms, the removed part is Gaussian.  In each case, the description of 4 images (as a matrix) is as follows:

- (1,1): denoised image

- (1,2): original image

- (2,1): difference

- (2,2): histogram of the difference


### 0.5 mm PD data (only magnitude, 8 Echoes, .img/.hdr files)

- Echo 1:
![PDecho1](https://github.com/hMRI-group/hMRI-toolbox/assets/124582866/c7847b93-3b22-45c9-a334-5c0f1dfb7985)



- Echo 8:

![PDecho8](https://github.com/hMRI-group/hMRI-toolbox/assets/124582866/68f97685-f7ef-4c10-bb42-72ef1850b8d2)



### 0.6 mm T1w data (both magnitude and phase, 5 Echoes for both, .nii/.json files)




- Magnitude (Echo 1):

![dpecho1mag](https://github.com/hMRI-group/hMRI-toolbox/assets/124582866/b2117517-7953-482a-bae7-3122f748295b)


- Phase (Echo 5):


![dpecho5Phase](https://github.com/hMRI-group/hMRI-toolbox/assets/124582866/2c1d572e-31d0-444b-964b-9f8180f78472)

## References
- Bazin, et al. (2019) "Denoising High-Field Multi-Dimensional MRI With Local
Complex PCA", Front. Neurosci. doi:10.3389/fnins.2019.01066
- https://github.com/piloubazin/imcn-imaging
