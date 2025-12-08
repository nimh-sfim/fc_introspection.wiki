This page of the wiki will provide some details regarding the notebooks that analyze the experiential data first, independently of any fMRI data. There are three notebooks involved in this process:

1. [```S10_Experiential_Data_TSNE_Clustering```](https://github.com/nimh-sfim/fc_introspection/blob/main/notebooks/S10_Experiential_Data_TSNE_Clustering.ipynb): this notebook does a first exploratory look at the data, and generates some of the panels in Figure 1.

| Relationship between SNYCQ items     | Radar Plot                        | T-SNE View | 
|-------------------------------------|------------------------|----------|
| [[/images/Figure1_Panel_b.png]] | [[/images/Figure1_Panel_f.png]]  | [[/images/Figure1_Panel_k.png]] |

2. [```S11_SNYCQ_Consistency_Identifiability```](https://github.com/nimh-sfim/fc_introspection/blob/main/notebooks/S11_SNYCQ_sbcNNMF_Hyperparameters.ipynb): this notebook looks at the consistency of in-scanner experience across repeated scanning sessions using three different methods. It also generates all panels in Figure 2.

| Consistency across scan sets    | Identifiability Matrix based on Experiential Data    | Identifiability Matrix based on fMRI Data | 
|-------------------------------------|------------------------|----------|
| [[/images/Figure2_Panel_a.png]] | [[/images/Figure2_Panel_b.png]]  | [[/images/Figure2_Panel_c.png]] |

3. [```S12_SNYCQ_Clustering_Confounds```](https://github.com/nimh-sfim/fc_introspection/blob/main/notebooks/S12_SNYCQ_Clustering_Confounds.ipynb): this notebook performs tha agglomerative clustering on the low dimensional representation of the data, does computations to answer the first experimental question described in the manuscript, and also creates the figures and does the stats to see if there were any differences in terms of motion, wakefulness, etc. across clusters.