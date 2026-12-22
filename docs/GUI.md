# Using TOTS GUI

We have also developed a graphical user interface (GUI) that allows users to specify inclusion criteria and visualize brain targets without having to write a settings file by hand.   

The following tab will provide the necessary information to use the GUI to run TOTS. 

For more in-depth information on the TOTS GUI, please see the TOTS GUI ReadMe file found below: 

```bash
/projects/standard/miran045/shared/code/internal/pipelines/simnibs_cifti_tools/wip_k_branch/simnibs_cifti_tools/GUI/TOTS/README.md
```

### GUI Environment Set Up

**Step 1.** Load up python environment

This can be done by typing the following into the command line: 

```bash
Python3 -m pip install numpy nilabel matplotlib
```
**Step 2.** Clone the TOTS repository and move to your cloned TOTS repo

To clone the TOTS repository, run the following from your working directory: 

```bash
git clone https://github.com/DCAN-Labs/simnibs_cifti_tools.git
```


**Step 3.** Open the TOTS GUI python script

Once in the cloned TOTS repo, this can be done by typing the following into the command line: 

```bash
python3 TOTS_gui.py
```
The GUI should launch and look like this: 

![GUI interface](TOTS_gui_screenshot.png)

**Step 4.** Ensure your data is organized in the following structure: 

```markdown
sub-123/ 
    ├── ses-01/
        ├── anat/
              ├── sub-123_ses-01_T1w.nii.gz
              ├── sub-123_ses-01_T2w.nii.gz                         # optional
              ├── sub-123_ses-01_hemi-L_midthickness.surf.gii
              ├── sub-123_ses-01_hemi-R_midthickness.surf.gii
              ├── sub-123_ses-01_hemi-L_pial.surf.gii               # optional
              ├── sub-123_ses-01_hemi-R_pial.surf.gii               # optional
              ├── sub-123_ses-01_hemi-L_inflated.surf.gii           # optional
              ├── sub-123_ses-01_hemi-R_inflated.surf.gii           # optional
              ├── sub-123_ses-01_hemi-L_white.surf.gii              # optional
              ├── sub-123_ses-01_hemi-R_white.surf.gii              # optional
        ├── dlabel/
              ├── sub-123_ses-01_func.dlabel.nii
              ├── sub-123_ses-01_aparc.dlabel.nii
```

Volumes must include `T1w`or `T2w` and use `.nii` or `.nii.gz`.

The session folder must contain `anat/` and `dlabel/`; files are read directly
from those folders. 

File names may include extra descriptors, but keep the role
words and hemisphere markers shown above. In other words, surface names must include `hemi-L` or `hemi-R` and the surface type
(`midthickness`, `pial`, `inflated`, or `white`). 


**Required for GUI processing:** 
 
  1. one functional dlabel (`func`, `functional`, or `bold` in the name), 
 
  2. one aparc dlabel, 
 
  3. left/right midthickness surfaces.
  
  
**Aparc choice:** when both standard and a2009s aparc dlabels are present, the a2009s file is used for processing.

**Optional for GUI processing:** 
  
  - T1w/T2w volumes and left/right pial,inflated, and white surfaces. 
  
  - The simulations wrapper created by **Save** additionally requires T1w and left/right pial and white surfaces. 
      
  - Pial and inflated surfaces enable OTaS preview figures; without both pairs, the OTaS wrapper skips that optional figure step.


**Step 4 (option 1).** Load the data using the .config tab

A sample config file can be found in 

```bash
/projects/standard/miran045/shared/code/internal/pipelines/simnibs_cifti_tools/wip_k_branch/simnibs_cifti_tools/templates/sample_config_file.sh
```

**Step 4 (option 2)** Load the data using the Browse and Load Data tab

**Note: when using this option, the data must be organized in a particular manner. Consult the TOTS GUI ReadMe file (Line 41) for a breakdown on the expected data structure.**

The TOTS GUI will expect your loaded data to follow the following naming conventions for subject ID and session:

```bash
sub-<SID> ses-<VISIT>
```
### Inclusion Rules

After loading in a config file, you may select which functional brain network, lobe, hemisphere, or grayordinate index to include.

After you have made your selections, click the add to cart button. Now, you should see your inclusion rules in the Cart Items section. The column count tells you the number of grayordinates included using your your criteria. 

The right side brain visualization panel should now reflect your cart item selection. 

Alternatively, you can import a .csv table to use as a template for your inclusion criteria. You can set your criteria by binary inclusion or by values using the inclusion and values tabs. 

You can also toggle the mode between "and"/"or"depending on whether you want your criteria to include your selected network and/or lobe and/or hemisphere. 

### GUI Visualization and Configurations

The TOTS GUI provides a brain visualization figure on the right hand panel that reflects changes made to the various configurations made on the left hand panel. 

The right hand panel also provides options to change (1) which surface or dlabel files are used, (2) what view of the brain to show, (3) what hemi-lobe to show (colorcoded based on selected hemisphere inclusion rule), or (4) add an additional dlabel file using the plus button. 

**Note: aparc and functional dlabel files have different carts. Thus, toggling between them will reset your cart.** 


### Save Options

The Save option allows you to save your inclusion table .csv file, a pipeline config file, and a simulation wrappers config file. 

The Advanced Save feature allows you to save additional files such as: 
 
 - grayordinate .csv file
 - MATLAB .csv file
 - Inclusion table
 - Targeting config json file
 - Pipeline config .sh file


### Advanced Settings

The Advanced Settings feature opens a new tab where you can change various pipeline settings including: 
 
 - Output folder path 
 - TOTS repo path
 - SimNIBS container path
 - Coil type
 - Threshold
 - SimNIBS version
 - Optimization type
 - Include SCAN islands

### Exploring Outputs

**Intermediary Outputs.** 

| File | Purpose |
|------|---------|
| `{SID}_inclusion_table.csv` | Full cortical surface table with an inclusion flag |
| `{SID}_LRdlabel_table_func.csv` | Selected cortical coordinates for the wrappers |
| `{SID}_index_hemi_lobe.csv` | Index-to-hemisphere/lobe map |
| `aparc/{SID}_table_native_aparc_2009.csv` | Aparc ROI table for MATLAB |

`<sub-id>_LRdlabel_table_func.csv` is used by the TOTS pipeline to make the `<sub-id>_inclusion_table.csv`. 

**Wrapper Outputs**

| File | Purpose |
|------|---------|
| `{SID}_simulations_wrapper.sh` | Slurm wrapper for the efield simulations |
| `{short_sid}_OTaS_wrapper.m` | MATLAB wrapper for target optimization |
| `start_TOTS_pipeline.sh` | Submits the wrappers as dependent Slurm jobs |
| `{SID}_config.sh` | Pipeline settings (loadable back into the GUI) |

`<sub-id>_simulations_wrapper` is used to generate all the simulation runs and submit to the job submitter. 

`<sub-id>_OTaS_wrapper.m` is used to determine the optimal coordinate. 

`start_TOTS_pipeline.sh` is used to execute the optimal target selection. 

`{SID}_config.sh` is a script saving your saved inclusion rules and other settings. You can reload it back into the GUI by using the load .config file feature. 

### Running TOTS

Now that all 7 outputs are created, we simply need to execute the start_TOTS_pipeline.sh script. 

From wherever you saved your outputs, run: 

```bash
bash start_TOTS_pipeline.sh
```

This will submit output `{short_sid}_OTaS_wrapper.m` as a dependency of `{SID}_simulations_wrapper.sh`


**Note:** When **Islands** is checked and the functional dlabel, pial, inflated, and
midthickness surfaces are available, `bash start_TOTS_pipeline.sh` submits
`make_run_generic_islands.sh` instead of `{short_sid}_OTaS_wrapper.m`
if the functional dlabel and/or surfaces inputs are missing, it falls back to the OTaS wrapper. Slurm logs land in `sct_submission/` and `OTaS/`under the output directory.

### Troubleshooting

- **"Expected a subject/session folder containing anat/ and dlabel/"**:
 
  Select the `ses-*` folder itself, not the subject or project folder.

- **Required files missing**: 
  
  Check the role words in the filenames
  (`func`/`bold` for the functional dlabel, `midthickness` for surfaces).
  
- **GUI fails to open headlessly**:
  
  Run it on a machine with a display, or use
  `ssh -X` forwarding.
  
- **Wrapper warnings on Save**: 
   
   Confirm the SCT repo path contains
  `wrapper_wip.sh`, `postprocessing/OTaS_template_v2.m`, and the referenced
  `Scripts_processing/` scripts, and that the SimNIBS container path exists.

