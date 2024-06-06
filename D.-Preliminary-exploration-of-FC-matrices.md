Once FC matrices for all scans were available, we spent some time looking at them in the following way:

1. We computed the average FC matrix for the whole sample. For this, we first Fisher transformed each individual matrix prior to averaging. Once the average was available, we did the inverse transformation to obtain the FC matrix representative of the whole sample.

2. We explored all the matrices either in the form of a video that shows them one after the other or by plotting them in the form of a carpet plot. We did this with different sorting schemes, including: correlation to the mean, covariance with the mean, cosine distance to the mean, correlation distance to the mean, and euclidean distance to the mean.

The notebook that contains the code used for these explorative analyses is [```S09_ExploreFCmatrices_Schaefer_AAL2```](https://github.com/nimh-sfim/fc_introspection/blob/main/notebooks/S09_ExploreFCmatrices_Schaefer_AAL2.ipynb). This notebook will not only plot figures on the notebook itself but also launch two different dashboards:

a) Carpet Plot dashboard: allows us to explore the whole sample in this form.

|           Carpet Plot Dashboard           |
|-------------------------------------------|
| [[/images/fcexploration_dashboard01.png]] |

b) Video Player dashboard: allows us to explore the whole sample by plotting each scan FC matrix in succession.

|          Video Player Dashboard           |
|-------------------------------------------|
| [[/images/fcexploration_dashboard02.png]] |

Both dashboard contain controls for selecting sorting the sorting scheme.