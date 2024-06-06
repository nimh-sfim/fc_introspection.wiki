# 1. Atlas Preparation

This project uses the 400 ROI version of the Schaefer Atlas sorted according to the 7 Yeo Networks. This atlas is publicly available [here](https://github.com/ThomasYeoLab/CBIG/tree/master/stable_projects/brain_parcellation/Schaefer2018_LocalGlobal). Becuase this atlas does not include subcortical regions, we rely on the AAL atlas to obtain regions of interest for subcortical structures.

The preparation of this atlas for this project takes place in notebook [```S07_PrepareAtlases_400```]((https://github.com/nimh-sfim/fc_introspection/blob/main/notebooks/S07_PrepareAtlases_400.ipynb). Here we provide some instructions on how to proceed, but for additional details on atlas preparation please check that notebook.

To start, please do as follows:

1. Create a local folder for brain parcellations: (e.g., ```/data/SFIMJGC_Introspec/2023_fc_intrsopection/atlases```)

2. Assign the full path of that folder to variable [```ATLASES_DIR``` in ```basics.py```](https://github.com/nimh-sfim/fc_introspection/blob/main/notebooks/utils/basics.py#L36).

3. Assign the name of the atlas (Schaefer2018_200Parcels_7Networks) to the [```ATLAS_NAME``` variable in ```basics.py```](https://github.com/nimh-sfim/fc_introspection/blob/main/notebooks/utils/basics.py#L37).

   > **NOTE**: Unless you are using a different version of the Schaefer Atlas, you can skip this step.

4. Create a sub-folder for the 400 Schaefer Atlas:
```bash
cd ${ATLASES_DIR}
mkdir ${ATLAS_NAME}
```

5. Copy the following files from their original location in CBIG repo (link above) to your local Schaefer Atlas folder:

* [```Schaefer2018_400Parcels_7Networks_order_FSLMNI152_2mm.nii.gz```](https://github.com/ThomasYeoLab/CBIG/tree/master/stable_projects/brain_parcellation/Schaefer2018_LocalGlobal/Parcellations/MNI/Schaefer2018_400Parcels_7Networks_order_FSLMNI152_2mm.nii.gz): 400 ROI Atlas / 7 Yeo Networks in MNI space on a 2mm grid.

* [```Schaefer2018_400Parcels_7Networks_order.txt```](https://github.com/ThomasYeoLab/CBIG/tree/master/stable_projects/brain_parcellation/Schaefer2018_LocalGlobal/Parcellations/MNI/freeview_lut/Schaefer2018_400Parcels_7Networks_order.txt): list of all ROI, their network membership and color code (RGB).

* [```Schaefer2018_400Parcels_7Networks_order.lut```](https://github.com/ThomasYeoLab/CBIG/tree/master/stable_projects/brain_parcellation/Schaefer2018_LocalGlobal/Parcellations/MNI/fsleyes_lut/Schaefer2018_400Parcels_7Networks_order.lut): same as above, but coded for FSL eyes.

* [```Schaefer2018_400Parcels_7Networks_order_FSLMNI152_2mm.Centroid_RAS.csv```](https://github.com/ThomasYeoLab/CBIG/tree/master/stable_projects/brain_parcellation/Schaefer2018_LocalGlobal/Parcellations/MNI/Centroid_coordinates/Schaefer2018_400Parcels_7Networks_order_FSLMNI152_2mm.Centroid_RAS.csv): information about each ROI centroid coordinates.

6. Create a folder for the aal2 atlas

```bash
cd ${ATLASES_DIR}
mkdir aal2
```

7. Download the AAL v2 atlas from [here](http://www.gin.cnrs.fr/wp-content/uploads/aal2_for_SPM12.tar.gz)

8. Unzip the contents of the downloaded file into ```${ATLASES_DIR}/aal2```. Only aal2.nii.gz and aal2.nii.txt are needed.

Once you complete steps 1 - 8, go to ```S07_PrepareAtlases_400``` and continue there. Some of the instructions shown above are also in the notebook. No need to perform the steps twice.


# 2. Extraction of ROI representative timeseries

At this point we have our data fully pre-processed and an atlas ready to use. The next step is to extract represenative timeseries per ROI/scan. This is accomplished via the [```S08_Extract_ROI_ts```](https://github.com/nimh-sfim/fc_introspection/blob/main/notebooks/utils/S08_Extract_ROI_ts.ipynb) notebook, which relies on AFNI program ```3dNetCorr```(https://afni.nimh.nih.gov/pub/dist/doc/program_help/3dNetCorr.html) to do so.
