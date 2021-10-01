## Directory Structure 

To comply with both [BIDS specification](https://bids-specification.readthedocs.io/en/stable/) and [Snakemake standard](https://snakemake.readthedocs.io/en/v6.5.4/snakefiles/deployment.html#distribution-and-reproducibility), the following directory structure has been adopted (with example intermediate workflows):

```
parent_directory
├── results
│   └── dataset_description.json
|   └── sub-001
|   └── sub-002
|   └── sub-...
|   └── sourcedata
│   │   ├── hippunfold 
|   │   |   ├── sub-001
|   │   |   ├── sub-002
|   │   |   └── sub-...
|   │   └── freesurfer
|   │   └── fmriprep
```

### results 

The top-level directory retains a single `results` folder containing all of the processed data. This `results` folder contains the **final** output (eg. necessary files) of the workflow and stores them according to the BIDS standard. To comply with the standard, a `dataset_description.json` file is also included in this results folder.

### sourcedata

`sourcedata` contains the intermediate files generated to produce the final output. The directory is named to comply with the BIDS standard, while also being ignored by the BIDS validator. Each sub-directory within this directory is associated with a `.smk` file, with individual subject directories nested within the sub-directories.

