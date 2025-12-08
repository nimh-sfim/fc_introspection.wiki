This page of the wiki will provide some details regarding the notebooks that analyze the experiential data first, independently of any fMRI data. There are three notebooks involved in this process:

1. [```S10_Experiential_Data_TSNE_Clustering```](https://github.com/nimh-sfim/fc_introspection/blob/main/notebooks/S10_Experiential_Data_TSNE_Clustering.ipynb): this notebook does a first exploratory look at the data, and generates some of the panels in Figure 1.

| Relationship between SNYCQ items     | Radar Plot                        | T-SNE View | 
|-------------------------------------|------------------------|----------|
| [[/images/Figure1_Panel_b.png]] | [[/images/Figure1_Panel_f.png]]  | [[/images/Figure1_Panel_k.png]] |

2. [```S11_SNYCQ_Consistency_Identifiability```](https://github.com/nimh-sfim/fc_introspection/blob/main/notebooks/S11_SNYCQ_sbcNNMF_Hyperparameters.ipynb): this notebook looks at the consistency of in-scanner experience across repeated scanning sessions using three different methods. It also generates all panels in Figure 2.

| Consistency across scan sets    | Identifiability Matrix based on Experiential Data    | Identifiability Matrix based on fMRI Data | 
|-------------------------------------|------------------------|----------|
| [[/images/Figure2_Panel_a.png]] | [[/images/Figure2_Panel_b.png]]  | [[/images/Figure2_Panel_c.png]] |

3. [```S12_Experiential_ICQF```](https://github.com/nimh-sfim/fc_introspection/blob/main/notebooks/S12_SNYCQ_Clustering_Confounds.ipynb): This notebook applies the ICQF algorithm to the experiential data to compute the two latent dimensions of thought (TP1 and TP2). It creates some of the panels in Figure 1 and Supplementary Figure 4.

| ICQF View of Experiential Data     | TP1 to SNYCQ Relationship                        | TP2 to SNYCQ Relationship | 
|-------------------------------------|------------------------|----------|
| [[/images/Figure1_Panel_c.png]] | [[/images/Figure1_Panel_d.png]]  | [[/images/Figure1_Panel_e.png]] |
