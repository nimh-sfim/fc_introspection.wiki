# STEP 0 - Download the data

To start working on this project, make sure you have downloaded the anatomical and functional resting-state scans of the MPI_Lemon dataset to your computer. You will also need to have the behavioral data.

* Imaging Data available [here](https://openneuro.org/datasets/ds000221/versions/1.0.0)

* Behavioral data available [here](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/VMJ6NV)

You will need to set the location of the data in ```notebooks\util\basics.py```. In particular make sure to provide the correct values to variables ```ORIG_FMRI_DIR``` and ```ORIG_BEHAV_DIR```.

# STEP 1 - Obtain basic information about the dataset
 
```S00_OrganizeData``` inspect the downloaded dataset and generate three outputs:

* ```resources/data_info/NC_sbj_rest_and_snycq.txt```: List of subjects with resting data that has a completed SNYCQ dataset and save it to 

* ```resources/data_info/SNYCQ_Preproc.pkl```: Dataframe with all the responses to the SNYCQ. In this dataframe, rows corresponds to different runs and columns correspond to each of the SNYCQ questions.

* ```resources/data_info/NC_anat_info.pkl```: Dataframe with information about when anatomical data was acquired for each subject (e.g., ses-01 or ses-02). This dataframe will be used in STEP02 to generate the correct calls to the structural pipelines.

Runs all cells in this notebook, check the printed outputs and ensure the three primary output files are generated in the ```resources/data_info``` folder.