The purpose of this module is to implement different types of methods for denoising of raw/processed MRI images. On the batch GUI different methods can be accessed by choosing the method under `Denoising method for raw/processed images`. We give a description below for each available method.

# LC-PCA Denoising

This module implements LC-PCA denoising from

Bazin, et al. (2019) "Denoising High-Field Multi-Dimensional MRI With Local Complex PCA", Front. Neurosci. [doi:10.3389/fnins.2019.01066](https://doi.org/10.3389/fnins.2019.01066)

The Java module for this denoising method was originally written by Pilou Bazin. In the denoising module, we implement a Java-Matlab interface together with the pre-compiled .jar files which makes it possible to run LC-PCA denoising in the Matlab environment of hMRI-toolbox with both magnitude and (optional) phase images. In the `Example Test Images` section below, we offer a selection of example original/denoised images to illustrate that Gaussian noise was removed and the Java-Matlab interface is working.

## Notes to read before running

This is not a big concern for magnitude-only data but for magnitude and phase data, you might need to increase the Java heap memory. In our case, for our data, ~10GB was enough, perhaps even less is enough but we did not check this. Please set an appropriate Java heap memory size depending on your data set, if you do not want to bother about this, maybe set a high number.

The module has pretty much all the functionalities that the other modules possess currently:

- Creation of Results and Supplementary directories (supplementary directory contains the logs, processing parameters, local dimension and residual maps). Results contains the denoised images and metadata sidecar json files.

- Creation of warnings/errors in case minimum requirements are not met and there are missing inputs.

- Extended metadata writing to the resulting denoised images that carries the denoising parameters.

- Included in the metadata of the resulting images is the acquisition parameters (if available) so that the denoised images can be fed back to the toolbox through dependencies.

## Matlabbatch GUI input parameters

1. **Enter images to be denoised as contrasts: PDw (required), T1w (optional), MTw (optional)**

If you have `only one type of contrast` this should be entered into the PDw field at the beginning. Each specific contrast has two further components:

+ **Magnitude input (required)**:
Magnitude images need to be entered here and they are required. If you are planning to enter (optional) phase images as well, you need to enter both sets of images in the same order.

+ **Phase input (optional)**:
The phase input is optional and can be left as is, if you do not wish to enter any phase images.

2. **Processing parameters**

You can either stick with metadata and standard defaults parameters (recommended) or select your own customised defaults file. For possible modification of default parameters, please be careful about which parameters are required and which parameters are optional.

3. **Standard deviation cut off**

This parameter is the factor of the local noise level to remove PCA components. Higher values remove more components. The optimal cutoff can be increased when including more images. We recommend the following cut-off sizes for various image numbers: 5-10: 1.05, 10-20: 1.10, 20+: 1.20. The default set value (which should work well for most datasets) is 1.05.

4. **Neighborhood size**

This parameter sets the size of the local PCA neighborhood. Though the default size is 4, a size of 3 works better in lower resolutions. The default set value here is 4.

## Example Test Images

What is most important in these examples is what is removed and whether or not it is the Gaussian noise. As seen in the histograms, the removed part is Gaussian. In each case, the description of 4 images (as a matrix) is as follows:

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
Complex PCA", Front. Neurosci. [doi:10.3389/fnins.2019.01066](https://doi.org/10.3389/fnins.2019.01066)
- https://github.com/piloubazin/imcn-imaging
- More details on implementation, acknowledgements etc. can be found in the original pull request description:
[Initial denoising module PR](https://github.com/hMRI-group/hMRI-toolbox/pull/97)

# MPPCA denoising

Marchenko–Pastur principal component analysis (MPPCA) denoising uses local spatial redundancy and random-matrix theory to distinguish noise-dominated components from signal components, reducing noise while aiming to preserve image detail. The method can be applied to redundant MRI data, including the input contrasts described here. The hMRI toolbox implementation accepts PDw, T1w, and MTw images, and supports denoising **magnitude images or both magnitude and phase images** when both are provided.

**References:** Veraart et al., NeuroImage (2016) 142, p 394-406. Does, MD al., Magn Reson Med. (2019) 81,p 3503– 3514.

## MatlabBatch GUI parameters:

- **(required) Magnitude PDw images:** Select the proton-density-weighted images to include in processing (required).
- **Magnitude  T1w images:** Select the T1-weighted images to include in processing.
- **Magnitude MTw images:** Select the magnetization-transfer-weighted image to include in processing.
- **(optional) Phase images:** Provide phase images to the corresponding fields in PDw, T1w and MTw.
- **Neighborhood size:** Sets the local spatial neighborhood used for the MPPCA estimate. As examples, we used 4 for the hMRI toolbox demodata; in Veraart et al., *NeuroImage* (2016) 142, pp. 394–406, sizes 5 and 7 are also used for different cases. 
- **Mask:** By default, no masking is used. Select a mask as a NIfTI file for masked processing. If the mask contains NaN values, they will be converted to zero during processing.


# Adaptive denoising

Adaptive denoising smooths data by assigning weights to neighboring voxels according to their similarity, helping reduce noise while preserving image structure. This implementation applies the method to multiparameter mapping (MPM) data, using local patches to compare image neighborhoods. It accepts PDw, T1w, and MTw images, which are first used to for the calculation of an R2* map. Namely, the general procedure estimates the signal decay across echo times using nonlinear least squares, producing model coefficients, their inverse covariance, and a noise estimate for each voxel. In this implementation, an existing log-linear ordinary least-squares method within the toolbox is used as an approximation, and its output is used to construct the model coefficients and inverse covariance in signal space. 

**References:** Mohammadi et al., WIAS Preprint 2432 (2017). Polzehl and Tabelow, Magnetic Resonance Brain Imaging, 2nd revised edition (2023). Polzehl et al., Journal of Statistical Software (2020) 95(6), p 1–27.

## MatlabBatch GUI parameters

- **PDw images:** Select the proton-density-weighted images to include in processing.
- **T1w images:** Select the T1-weighted images to include in processing.
- **MTw images:** Select the magnetization-transfer-weighted images to include in processing.
- **Kstar:** Sets the number of iterations in the adaptive denoising procedure. The default is 16; increasing the iteration count allows the adaptation procedure to proceed through more iterations.
- **Patchsize:** Sets the size of the patches used for local comparison between image neighborhoods. The default is 2; this parameter controls the spatial extent of the patch comparison.
- **Ladjust:** Correction factor for the adaptation parameter. The default is 1.
- **Mask:** By default, no masking is used. Select a mask as a NIfTI file for masked processing. If the mask contains NaN values, they will be converted to zero during processing.
