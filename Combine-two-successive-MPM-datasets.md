## Obtain error maps

By using the following hmri local defaults file

[hmri-local-defaults-errormaps](https://github.com/hMRI-group/hMRI-toolbox/blob/master/examples/hmri_local_defaults_errormaps.m)

which turns on the parameter `hmri_def.errormaps` on this line

https://github.com/hMRI-group/hMRI-toolbox/blob/12d8b28e9176e510144be9eb407510ad50bb7bf4/examples/hmri_local_defaults_errormaps.m#L46

one can, in particular, obtain the following additional maps in the `Results/Supplementary` directory

```
anon_s2018-02-28_18-26-185345-00001-00224-1_RFSC_PD_param_error.nii
anon_s2018-02-28_18-26-185345-00001-00224-1_RFSC_R1_param_error.nii
anon_s2018-02-28_18-26-185345-00001-00224-1_RFSC_MTsat_param_error.nii
```

These error maps now can be used in the `Combine two successive MPM datasets` module, in order to obtain a robust combination of two aquisitions.

## Combine two successive MPM datasets

