# Quickstart Guide

The goal of this section is to help users get started using this tool as quickly as possible by focusing on the bare essentials.

While it is possible to run TOTS using the command line, it is strongly recommended to use a settings script. Compared to using the command line, using a settings script enables reproducibility and streamlines troubleshooting. 

This guide will help familiarize users with a basic TOTS setting script containing the essential flags and arguments to run TOTS. 

## Setting Script Set Up

There will be three main steps to set up your TOTS setting script:

**Step 1:** Create a new bash script in your favorite text editor.

**Step 2:** Copy and paste the Template Settings Script content from below.

**Step 3:** Replace the arguments on the right side of each flag with the full paths for each file. 


## Flags and Arguments

For the purpose of this documentation, a **flag** is anything that starts with a `--` and the **argument** is what the user provides after the flag. 

For all flags it is assumed the argument is provided a space after the flag. 

For instance, in `--SID sub-fake01` the flag `--SID` and argument `sub-fake01` would tell the pipeline that the subject identifier is `fake-01` 

while `--VISIT ses-fake02` would tell the pipeline that the session identifier is `fake-02`.

We will break down the content of the template script chunk by chunk in the following sections. 


## Template Settings Script

To run TOTS, we recommend using a settings script that utilizes the following structure: 

```bash
path_to_sct_repo=/projects/standard/miran045/shared/code/internal/pipelines/simnibs_cifti_tools/wip_k_branch/simnibs_cifti_tools

${path_to_sct_repo}/preprocessing/settings_file_reader.sh \
--P_SCT_REPO ${path_to_sct_repo} \
--work_location /full_path/desired_work_location/sub-fake01 \
--SID sub-fake01 \
--VISIT ses-fake01 \
--brain_target dlpfc \
--threshold 99.5 \
--P_F_dlabel /full_path/data/TemplateMatching/sub-fake01/sub-fake01_ses-fake01_task-restMENORDICrmnoisevols_space-fsLR_den-91k_desc-denoised_bold_spatially_interpolated_template_matched_Zscored_scanthresh3_recolored.dlabel.nii \
--P_A_dlabel /full_path/input_data/sub-fake01/fake01.aparc.32k_fs_LR.dlabel.nii \
--P_A_dlabel_2009 /full_path/input_data/sub-fake01/fake01.aparc.a2009s.32k_fs_LR.dlabel.nii \
--P_T1w /full_path/data/ses-fake01/anat/sub-fake01_ses-fake01_run-01_T1w.nii.gz \
--P_T2w /full_path/data/ses-fake01/anat/sub-fake01_ses-fake01_run-01_T2w.nii.gz \
--P_L_mdthk_native /full_path/input_data/sub-fake01/sub-fake01_ses-fake01_run-01_space-fsLR_den-32k_hemi-L_desc-msmsulc_midthickness.surf.gii \
--P_R_mdthk_native /full_path/input_data/sub-fake01/sub-fake01_ses-fake01_run-01_space-fsLR_den-32k_hemi-R_desc-msmsulc_midthickness.surf.gii \
--P_L_pial_native /full_path/input_data/sub-fake01/sub-fake01_ses-fake01_run-01_space-fsLR_den-32k_hemi-L_desc-msmsulc_pial.surf.gii \
--P_R_pial_native /full_path/input_data/sub-fake01/sub-fake01_ses-fake01_run-01_space-fsLR_den-32k_hemi-R_desc-msmsulc_pial.surf.gii \
--P_L_white_native /full_path/input_data/sub-fake01/sub-fake01_ses-fake01_run-01_space-fsLR_den-32k_hemi-L_desc-msmsulc_white.surf.gii \
--P_R_white_native /full_path/input_data/sub-fake01/sub-fake01_ses-fake01_run-01_space-fsLR_den-32k_hemi-R_desc-msmsulc_white.surf.gii \
--path_L_inflated /full_path/input_data/sub-fake01/sub-fake01_ses-fake01_run-01_space-fsLR_den-32k_L_desc-hcp_inflated.surf.gii \
--path_R_inflated /full_path/input_data/sub-fake01/sub-fake01_ses-fake01_run-01_space-fsLR_den-32k_R_desc-hcp_inflated.surf.gii \
```

## Settings Script Walkthrough

Your settings script begins with the path to where your cloned version of TOTS is calling the settings_file_reader.sh script. 

In the first line, change the argument for the flag `path_to_sct_repo` with the path to your cloned TOTS repository: 

```bash
path_to_sct_repo=/projects/standard/miran045/shared/code/internal/pipelines/simnibs_cifti_tools/wip_k_branch/simnibs_cifti_tools
```

In the second line, cast path_to_sct_repo as a variable and point it to the settings_file_reader.sh script as shown in the example script: 

```bash 
${path_to_sct_repo}/preprocessing/settings_file_reader.sh \
```

### Input and Output Locations

After providing the input file paths, we need to provide input and output locations for the scripts to find each other. To do this, you will need to provide the full path to the cloned TOTS repository (--P_SCT_REPO) and where you would like the outputs to be stored (--work location)

| Category | Argument | Sample |
| -------- | ------- | ------- |
| Full_path_SCT_repo | --P_SCT_REPO | /full/path/simnibs_cifti_tools |
| Work directory | --work_location | /full/path/desired/location |


### Subject Labels

The last two flags are used to determine output locations as well as to ensure simulations are generated for unique subject id and visit id combinations.

| Category | Argument | Sample |
| -------- | ------- | ------- |
| Subject ID | --SID | fake01 |
| Visit ID | --VISIT | ses-1 |

The third and fourth flags allow you to specify a brain area for TOTS to target and a threshold for e-field retention. The table below details a list of accepted targets and how to specify the threshold: 

| Category | Argument | Options |
| -------- | ------- | ------- |
| Brain target | --brain_target | all, dlpfc, or any combination of functional brain networks as a comma separated list without spaces (see table below) |
| Threshold | --threshold | any percentage greater than 0 and less than 100. i.e. 99.5 |

Here is a list of functional networks acceptable as `--brain_target` inputs :

```text
Auditory_net, Cingulo-Opercular_net, Default_Mode_net, 
Dorsal_Attention_net, Frontoparietal_net, Medial_Temporal_Lobe_net, 
Parietal_Medial_net, Parieto-Occipital_net, Salience, 
Sensorimotor_Lateral_net, Sensorimotor_Medial_net, Temporal_Pole_net, 
Ventral_Attention_net, Visual_net, Somato-cognitive-action_net
```

Notice in the template setting script:

```bash
path_to_sct_repo/preprocessing/settings_file_reader.sh \
  --brain_target dlpfc \
  --threshold 99.5 \
```

the brain target is set as the dorsolateral prefrontal cortex (dlpfc) and the e-field threshold at a threshold of 99.5. 

Also, notice the syntax of the setting script. There is a `\` symbol one space after each flag-argument pairing. Ensure the preceding flag-argument pairing follows this syntax before moving on to the next argument on a new line. 


### Required Inputs

The next flags in the settings script specify the full paths for the 13 mandatory input files. These include: 

  - 3 Dlabel files 
  - T1 weighted
  - T2 weighted
  - Left Native 32k resolution midthickness surfaces 
  - Right Native 32k resolution midthickness 
  - Left Native 32k resolution white
  - Right Native 32k resolution white
  - Left Native 32k resolution pial 
  - Right Native 32k resolution pial
  - Left 32k inflated
  - Right 32k inflated

### Required Input File Paths

To streamline the process, refer to the table below for the full path structure of each mandatory input file. The full path for each file should be supplied after the provided argument: 

| File | Argument | Sample |
| -------- | ------- | ------- |
| func_dlabel.nii | --P_F_dlabel | full/path/path_LR_func_dlabel.nii |
| aparc_aseg_dlabel.nii | --P_A_dlabel | full/path/aparc_aseg_dlabel.nii |
| aparc_aseg_2009_dlabel.nii | --P_A_dlabel_2009 | full/path/aparc_aseg_2009_dlabel.nii |
| T1 structural file | --P_T1w | full/path/path_T1.nii.gz |
| T2 structural file | --P_T2w | full/path/path_T2.nii.gz |
| Left_32k_midthickness.surf.gii | --P_L_mdthk_native | full/path/path_L_32k_midthickness.surf.gii |
| Right_32k_midthickness.surf.gii | --P_R_mdthk_native | full/path/path_R_32k_midthickness.surf.gii |
| Left_32k_pial.surf.gii | --P_L_pial_native | full/path/path_L_32k_pial.surf.gii |
| Right_32k_pial.surf.gii | --P_R_pial_native | full/path/path_R_32k_pial.surf.gii |
| Left_32k_white.surf.gii | --P_L_white_native | full/path/path_L_32k_white.surf.gii |
| Right_32k_white.surf.gii | --P_R_white_native | full/path/path_R_32k_white.surf.gii |
| Left_inflated_32k.surf.gii | --P_L_inflated | full/path/path_L_32k_inflated.surf.gii |
| Right_inflated_32k.surf.gii | --P_R_inflated | full/path/path_R_32k_inflated.surf.gii |

**To note: the aparc_aseg is not currently being used yet is still mandatory at this time. This file was used to define the left dlpfc using the subjects anatomical regions yet we found results were unstable. We now use an inclusion/exclusion table based on grayordinate index.**

For further guidance regarding imaging inputs see [Imaging files](./dependancies.md).

TOTS supports many more optional flag-argument pairings. See the Users Guide tab for more information. 

## Running TOTS

To run the pipeline simply execute your settings script.

If you saved the script as `settings_file.sh`, this can be done by typing `bash settings_file.sh` 

## Outputs

Once a run is completed, all the files will be saved in the folder you defined as the work_location folder in the settings script. Within the work_location folder, nested subjectID and visitID folders will be created. 

For instance, if the setting script defined: 

`--SID sub-fake01 --VISIT ses-fake01 --work_location /full_path/desired_work_location/sub-fake01`

then the output folder for the optimal targets would be `/full_path/desired_work_location/sub-fake01/sub-fake01_OTaS`). 

Within the output directory, TOTS generates a folder for intermediary outputs and a folder for optimal targets. 

The intermediaries folder contains dlabel islands and e-fields detailing the percent e-field preserved within each network. 

The optimal target folder contains the main deliverables, including optimal targets, e-field dscalars, and brainsight files for each target network. 

An example output tree is shown below:

```markdown
├── /home/sub-fake01_OTaS  
    ├── intermediaries
        ├── dlabel_islands
        └── percent_preserved_Efield_within_network
    ├── optimal_targets
        └── Cingulo-Opercular        
            ├── Optimal_target_1_gy_##
            ├── Optimal_target_2_gy_##
            ├── Optimal_target_3_gy_##
            ├── sub-fake01_Cingulo-Opercular_net
            └── sub-fake01_L_dlpfc
        └── Ventral_Attention        
            ├── Optimal_target_1_gy_##
                └── coord_native.csv
                └── opt_coil_position_brainsight.txt
                └── opt_matrix.txt
                └── optimal_target_1_dscalar.png
                └── sub-fake01_ses-fake01_Efield_cifti_native.dscalar.nii
            ├── Optimal_target_2_gy_##
            ├── Optimal_target_3_gy_##
            ├── sub-fake01_Ventral_Attention_net
            ├── sub-fake01_L_dlpfc
            └── optimal_target_1_dscalar.png
            └── optimal_target_1_dscalar.scene
            └── optimal_target_1_dscalar.spec
            └── optimal_target_2_dscalar.png
            └── optimal_target_2_dscalar.scene
            └── optimal_target_2_dscalar.spec
            └── optimal_target_3_dscalar.png
            └── optimal_target_3_dscalar.scene
            └── optimal_target_3_dscalar.spec            
            └── sub-fake01_L_dlpfc_prctile_99_5_best_gy.csv
            └── sub-fake01_Ventral_Attention_L_dlpfc_prctile_99_5_best_gy.csv
            └── sub-fake01_Ventral_Attention_Ventral_Attention_net_prctile_99_5_performance.csv
            └── sub-fake01_Ventral_Attention_Ventral_Attention_net_prctile_99_5_best.csv
```

The final output of this pipeline is contained within the folder for the optimal target in the network of interest. 

For example, if your network of interest was the Ventral Attention network, you would look inside 

```bash
/desired_work_location/sub-fake01/sub-fake01_OTaS/optimal_targets_Ventral_Attention/Optimal_target_1_gy_##`
```
In this directory there is an opt_coil_position_brainsight.txt file that can be directly uploaded into Brainsight for TMS stimulations along with four other files: 

```markdown
└── Ventral_Attention        
            ├── Optimal_target_1_gy_##
                └── coord_native.csv
                └── opt_coil_position_brainsight.txt
                └── opt_matrix.txt
                └── optimal_target_1_dscalar.png
                └── sub-fake01_ses-fake01_Efield_cifti_native.dscalar.nii
```

### Note regarding intermediary outputs

The intermediary simulations are stored at the location specified during the `--OUTPUT_FOLDER` argument nested by subject ID and Visit like `output_folder/subjid/session`. 
By default this is set to start from the current working directory when the `settings_file_reader.sh` script gets executed. 
It is recommended to set this to a place that stays the same between simulations for the same subject and session to speed up the process.
Example: `--OUTPUT_FOLDER /scratch.global/baron063/simulation_outputs --SID fake01 --VISIT ses-1`
Example root simulation path: `/scratch.global/baron063/simulation_outputs/fake01/ses-1/`

