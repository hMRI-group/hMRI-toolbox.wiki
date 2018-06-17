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
- *Protocol consistency*: when reviewing the data before processing, check all data sets have been acquired with consistent acquisition parameters (i.e. critical parameters are identical, while e.g. slice orientation and position will differ from one subject ot the next). No fully integrated tool is provided for that purpose (yet), but all required tools are availabe in the metadata library for a user familiar with Matlab to do so.
- *Batching and data processing*: when preparing a batch to process your data, metadata can conveniently be retrieved directly from the metadata (e.g. RepetitionTime, diffusion directions and b-values) rather than hard coded in the script. Can be useful for standard SPM spatial processing, quality assurance, DWI processing...
- *In the hMRI toolbox*: metadata are used all along, from the DICOM header (to retrieve the appropriate acquisition parameters required to process the data) to information logged in the JSON metadata file of the output quantitative maps. (see below for an example). 

\caption{Metadata are stored as a Matlab structure in the JSON file associated to each output (NIfTI) image. 
The metadata structure can easily be retrieved using the following SPM/Matlab command:
\texttt{metadata = spm\_jsonread(<name of the JSON file>)}.
The metadata structure includes processing parameters, 
dependencies of the result on other input images as well as a summary description of each output image. 
As an example, the image type of each output $R_1$ image used to generate Figure~\ref{fig:RFcorrection2}
(including a summary description of the methods used to generate it) 
is provided below.
The highlighted lines (bold font) describe the type of B1 transmit bias correction applied, 
illustrating the user-friendly traceability of the processing steps used to generate an image.
The same information can be read directly from the JSON file using a text editor.}
\label{tab:metadata}       % Give a unique label
% For LaTeX tables use
\begin{tabular}{ll}
\hline\noalign{\smallskip}
Output map & \texttt{metadata.history.output.imtype} \\
\hline\noalign{\smallskip}
(A) $R1_{Ref}$ & \texttt{'R1 map [s-1]'} \\
                   & \textbf{\texttt{'- B1+ bias correction using provided B1 map (i3D\_EPI)'}} \\
                   & \texttt{'- RF sensitivity bias correction based on a per-contrast sensitivity measurement'}  \\
\hline\noalign{\smallskip}
(B) $R1_{UNICORT}$ & \texttt{'R1 map [s-1]'} \\
                   & \textbf{\texttt{'- B1+ bias correction using UNICORT'}} \\
                   & \texttt{'- RF sensitivity bias correction based on a per-contrast sensitivity measurement'}  \\
\hline\noalign{\smallskip}
(C) $R1_{None}$ & \texttt{'R1 map [s-1]'} \\
                   & \textbf{\texttt{'- no B1+ bias correction applied'}} \\
                   & \texttt{'- RF sensitivity bias correction based on a per-contrast sensitivity measurement'}  \\

 subset of them). the same acquisition parameters (within control consist during data processing (

## Processing parameter log files

\texttt{hMRI\_map\_creation\_rfsens\_params.json} & RF sensitivity bias correction parameters (measured sensitivity maps)\\
\texttt{hMRI\_map\_creation\_b1map\_params.json} & B1 transmit map estimation: acquisition and processing parameters\\
\texttt{hMRI\_map\_creation\_job\_create\_maps.json} & Create hMRI maps: acquisition and processing parameters\\
\texttt{hMRI\_map\_creation\_mpm\_params.json} & Acquisition and processing parameters used for the current job\\
\texttt{hMRI\_map\_creation\_quality\_assessment.json} & Quality assessement results (Appendix~\ref{sec:qa})\\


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