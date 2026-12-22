# Using TOTS GUI

We have also developed a graphical user interface (GUI) that allows users to specify inclusion criteria and visualize brain targets before running TOTS.  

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

**insert picture of GUI below**

**Step 4 (option 1).** Use the load .config tab

A sample config file can be found in 

```bash
/projects/standard/miran045/shared/code/internal/pipelines/simnibs_cifti_tools/wip_k_branch/simnibs_cifti_tools/templates/sample_config_file.sh
```

**Step 4 (option 2)** Use the Browse and Load Data tab

**Note: when using this option, the data must be organized in a particular manner. Consult the TOTS GUI ReadMe file (Line 41) for a breakdown on the expected data structure. **

The TOTS GUI will expect your loaded data to follow the following naming conventions for subject ID and session:

sub-<SID> ses-<VISIT>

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
* grayordinate .csv file
* MATLAB .csv file
* Inclusion table
* Targeting config json file
* Pipeline config .sh file


### Advanced Settings

The Advanced Settings feature opens a new tab where you can change various pipeline settings including: 
* Output folder path 
* TOTS repo path
* SimNIBS container path
* Coil type
* Threshold
* SimNIBS version
* Optimization type
* Include SCAN islands

### Exploring Outputs

**1.** An inclusion table .csv file which has columns showing the grayordinate index, ROI, coordinate, hemisphere, lobe, and whether it was included (1) or not (0). 

Intermediary Outputs: 
**2.** <sub-id>_LRdlabel_table_func.csv 
**3.** <sub-id>_inclusion_table.csv
**4.** <sub-id>_index_hemi_lobe.csv

<sub-id>_LRdlabel_table_func.csv is used by the TOTS pipeline to make the <sub-id>_inclusion_table.csv. 

**5.** <sub-id>_simulations_wrapper
This is used to generate all the simulation runs and submit to the job submitter. 

**6.** <sub-id>_OTaS_wrapper.m
This is used to determine the optimal coordinate. 

**7.** start_TOTS_pipeline.sh

### Running TOTS

Now that all 7 outputs are created, we simply need to execute the start_TOTS_pipeline.sh script. 

From wherever you saved your outputs, run: 
```bash
bash start_TOTS_pipeline.sh
```

This will submit output 6 as a dependency of output 5. 



