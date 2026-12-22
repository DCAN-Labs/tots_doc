# Installation

The following will describe the installation steps needed prior to running TOTS. 

The first step is to ensure your have the system requirements needed to run TOTS. 

## System Requirements


### Step 1: Ensure you have working versions of: 

  - Matlab
  - Workbench Command
  - SLURM
  - Bash
  - Singularity


### Step 2 (option 1): To run TOTS, you will need to either load a conda environemnt or load in Python 3.6 and the following dependencies: 

  - nibabel
  - numpy
  - subprocess
  
To load in the python dependencies from the command line, enter the following from your working directory: 

```bash
Python3 -m pip install numpy nilabel matplotlib
```


### Step 2 (option 2): Alternatively, if you have access to MSI and faird share, you may load in the recommended conda environment instead of loading the Python dependencies from above

To load the recommended conda environment, run:
```bash
source /projects/standard/faird/shared/code/external/envs/miniconda3/load_miniconda3.sh
```


### Step 3: Obtain a container or singularity image for Simnibs 3

This will allow TOTS to generate FEMs and simulate electric fields. The container and singularity image can be found in [insert link to location]

TODO: Upload the `.sif` directly to share the .sif file.

Steps to do so
1. Create GitHub repo
2. Go to Releases
3. Upload `.sif` file

People then download via:
```bash
wget https://fullgithublink.com/releases/download/v1/myimage.sif
```

If the above doesn't work it will need to be converted into a proper docker file then uploaded to dockerhub. 
1. Convert SIF back to Docker
2. Push to Docker Hub (creating a free account or using an existing one)

Alternatively this `.sif` file can be added to an S3 bucket or hosted 



### Step 4: Clone TOTS from [Github repository NOT updated yet](https://github.com/DCAN-Labs/simnibs_cifti_tools) into your working directory. 

To clone the TOTS repository, run the following from your working directory: 

```bash
git clone https://github.com/DCAN-Labs/simnibs_cifti_tools.git
```


## Disclaimer

This software was built and developed on MSI and relies heavily on the resources available by this HCP environment. All system requirements are satisfied if you use this pipeline while on MSI.

# Set up for MSI user 

1. There is a current working version that was cloned from the [Github repository NOT updated yet](https://github.com/DCAN-Labs/simnibs_cifti_tools) located at: `/projects/standard/miran045/shared/code/internal/pipelines/simnibs_cifti_tools/production_branch/simnibs_cifti_tools`
2. This installation relies on a containerized Simnibs version 3 existing at `/projects/standard/faird/shared/code/internal/pipelines/container_simnibs/sing_test_simnibs_alone_debian.sif` plus the existing matlab installation version.
