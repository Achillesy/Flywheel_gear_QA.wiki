## Official website
[Docker Hub](https://hub.docker.com)

[Documents of FlyWheel](https://docs.flywheel.io/hc/en-us)
  * [Create custom reports with Data Views](https://docs.flywheel.io/hc/en-us/articles/360050654754-Create-custom-reports-with-Data-Views)
  * [Building A Matlab Gear](https://docs.flywheel.io/hc/en-us/articles/360019040653-Building-A-Matlab-Gear)

[Gear-toolkit’s Documentation](https://flywheel-io.gitlab.io/public/gear-toolkit/index.html)

[flywheel-tutorials](https://gitlab.com/flywheel-io/public/flywheel-tutorials)
  * [Batch Run Flywheel Gears with SDK](https://gitlab.com/flywheel-io/public/flywheel-tutorials/-/blob/master/python/batch-run-gears.ipynb)

## MATLAB
[Matlab Compiler Runtime](https://www.mathworks.com/products/compiler/matlab-runtime.html) MATLAB运行时

## Github 示例
[Gannet](https://github.com/scitran-apps/gannet): Build context for a Gear that can run Gannet. 
Gannet is a software package designed for the analysis of edited magnetic resonance spectroscopy (MRS) data. 

[mriqc](https://github.com/flywheel-apps/mriqc): Build context for a Flywheel Gear which runs the mriqc tool. 
MRIQC is part of the MRI image analysis and reproducibility platform offered by the CRN. 

[hcp-diff](https://github.com/flywheel-apps/hcp-diff): Flywheel Gear that runs the diffusion preprocessing steps of the Human Connectome Project Minimal Preprocessing Pipeline (MPP) described in Glasser et al. 2013. 

[dicom-mr-classifier](https://github.com/scitran-apps/dicom-mr-classifier): Extracts DICOM header **metadata** and determines measurement classification. Works with Siemens, Philips, and GE DICOM data.

[dcm2niix](https://github.com/scitran-apps/dcm2niix): Build context for a Flywheel Gear to execute dcm2niix.
Chris Rorden's dcm2niix is a popular tool for converting images from the complicated formats used by scanner manufacturers (DICOM, PAR/REC) to the simple NIfTI format used by many scientific tools. dcm2niix works for all modalities (CT, MRI, PET, SPECT) and sequence types.

[csv-import](https://github.com/flywheel-apps/csv-import): Parse a CSV and place CSV info into Subject info using the Python SDK

[bids-fmriprep](https://github.com/flywheel-apps/bids-fmriprep): Flywheel Gear which runs fMRIprep on BIDS-curated data.
This can run at the [project, subject or session](https://github.com/flywheel-apps/bids-fmriprep/blob/master/run.py#L48) level.
