# Modularized Tools

There are several features in the TOTS GitHub repository that are modularized. In other words, they can be run independently of the whole TOTS pipeline if desired.

## 1. Script to resample fMRIPrep native surfaces to 32k resolution

If your fMRIprep surface files are in a higher resolution than 32k, you may use this script to resample them to 32k. 

**Script location:**

`simnibs_cifti_tools/preprocessing/resample_native_surfaces.sh`

###Inputs:

The below inputs are positional paths.

1. `<path_fMRIprep_surfaces>` = The path to where the fMRIprep surfaces are.
 
  The path for the fMRIprep surface area needs to include this file:
  
  `*hemi-{L,R}_space-fsLR_desc-msmsulc_sphere.surf.gii`

2. `<path_template_files>` = Path to the template files directory. 

  You may downloaded this from [templateflow/tpl-fsLR](https://github.com/templateflow/tpl-fsLR). 


**To execute:**

Once you are in the script location directory, type the name of the script and supply the full paths to your fMRIprep surfaces and template files: 

`resample_native_surfaces.sh <path_fMRIprep_surfaces> <path_template_files>`

Example:

```bash
/projects/standard/miran045/shared/code/internal/pipelines/simnibs_cifti_tools/production_branch/simnibs_cifti_tools/preprocessing/resample_native_surfaces.sh \
  /scratch.global/baron063/shared/recode/testing \
  /projects/standard/miran045/shared/code/external/templateflow/tpl-fsLR
```

###Outputs: 

Will be in the same directory as working directory

* The terminal will state which files have been made
* The script also saves a log of this as resample_log.txt in the directory where you run the resample_native_surfaces.sh script.



##2. Convert annot files to aparc dlabel.nii files

This script converts annot files generated from the fMRI prep pipeline into aparc dlabel.nii files.

**Script location:**

`simnibs_cifti_tools/preprocessing/make_annot_dlabel.sh`

###Inputs:

1. `<ids>` = subject ids excluding the sub- prefix
2. `<output_dir>` =  the path to where the fmriprep_anat_derivitives_dir is
3. `<s3_bucket>` = the path to where sourcedata/freesurfer directory for the subject is
4. `<session>` = session label (01, 02, or combined)

**To Execute:**

`make_annot_dlabel.sh <ids> <output_dir> <s3_bucket_freesurfer> <session>`

Example:

```bash
/projects/standard/miran045/shared/code/internal/pipelines/simnibs_cifti_tools/production_branch/simnibs_cifti_tools/preprocessing/make_annot_dlabel.sh \
  TCBXX \
  /scratch.global/baron063/shared/recode/testing \
  s3://recode-rawdata/derivatives/fmriprep/sub-TCBXX/sourcedata/freesurfer/sub-TCBXX/ \
  ses-Y
```

###Outputs:

1. creates aparc dlabel.nii file in your specified output directory
2. States which files have been made in the terminal. Also saved as make_annot_dlabel_log.txt in the directory where you run make_annot_dlabel.sh



## Aux Tools

description of Aux Tools 

```
def check_if_fem_exist(output_folder):
“””
This function checks if the output_folder is an existing directory or not, if the FEM exists, and if the Mesh File exists. If the output folder doesn't exist, it creates a new directory for the output_folder. Based on the existence of the FEM and Mesh file, the function produces a boolean for each variable. If the FEM and or Mesh file doesn't exist, the function returns a false boolean for each variable. 
Arguments:
	output_folder: path to the output folder to store the results and FEM, if it doesn't exist, it will be created. 
Returns: 
	bool_fem_dir: a binary variable, having two possible values called “true” and “false.” If the FEM exists, the value is true. If the FEM doesn't exist, the value is false. 
	bool_fem_file: a binary variable, having two possible values called “true” and “false.” If the Mesh file exists, the value is true. If the mesh file doesn't exist, the value is false.

“”””
return bool_fem_dir and bool_fem_file
```
```
def get_ids(path_mri_processed_data):
“””
From the provided path to processed MRI data, the function creates variables indicating the subject ID and visit. 
Arguments:
	path_mri_processed_data: path to processed MRI data
Returns: 
	subjectID: name of the subject
	visit: session name
“”””
return subjectID, visit
```
```
def mni2native(subjectID,XYZ_atlas,full_path_to_simnibs_container,path_to_fem,path_to_this_code,output_folder):
“””
This function takes the XYZ coordinates in atlas space,  saves it in a csv file and uses it to convert the coordinates into native space using each participant's FEM. The function creates the output folder for the given coordinate in Native space. 
Arguments:
	subjectID: name of subject
	XYZ_atlas:  coordinate of vertex in atlas space in X Y Z format 
	full_path_to_simnibs_container: full path to the simnibs container 
	path_to_fem: structure of path to access each participants FEM 
	path_to_this_code:
	output_folder: path to the output folder to store the results
Returns: 
	XYZ_native: coordinate of vertex in native space in X Y Z format 
“”””
return XYZ_native
```

```
def get_coord_from_csv_file(csv_file):
“””
This function takes a csv file and formats it into an array. 
Arguments:
	csv_file: The CSV (Comma-Separated Values) file format contains structured information that is separated. This file stores a desired coordinate. 
Returns: 
	XYZ_array: Arrays are used to store multiple values in one single variable. This 
array stores the coordinate of vertex in native space

“”””
return XYZ_array
```
```
def write_coord_to_csv_file(coordinate_csv_file_name,XYZ_array):
“””
This function takes the coordinate array and writes it into a csv file. This csv is in the format needed for simnibs. 
Arguments:
	coordinate_csv_file_name: creates a csv file named after the desired 
	coordinate containing the coordinate in a format that is accepted by simnibs. 
	XYZ_array: Arrays are used to store multiple values in one single variable. This 
	array stores the coordinate of vertex in native space
“”””
```

## Cifti to Volume (Atlas and Native)

You can use this script to map the content of a cifti file (e.g. dscalars, pscalars, dlabels) into a volume file (yes, no white matter) in both atlas space and in native space. White matter would be filled with NaN's. (check if nifti accept NaN's)
This conversion includes cortical and subcortical structures. 

### Inputs

    - Mandatory Inputs:
      1. Cifti file , File that contain the values to be mapped into the volume. 
      2. Cortical ribbons (pial and white matter, left and right)
      3. Subject Volume reference (can be native or atlas, but should match the space used in the cifti file inpug)
    
    - Optional Inputs:
      1. Atlas to native transformation matrix

### Outputs

Output volume in same space

Will be in 

## Volume to Cifti (Atlas and Native)

- Description
- Input
- Output

## Read coordinates from file

## Cifti to table of coordinates with label (i.e. Network label) (Base for Brain_to_coordinate_text)

## Extract brain structures (from aseg, dlabel, to cifti and/or volume)
