The second question we try to answer in this work is whether systematic differences in in-scanner thought patterns can yield significant differneces in FC. To do this, we rely on [Network-based Statistics](https://www.sciencedirect.com/science/article/pii/S1053811910008852?via%3Dihub) as implemented in the [NBS toolbox](https://www.nitrc.org/projects/nbs/).

The notebooks involved in this part of the analyses are:

1. [```S13_NBS_prepape```](https://github.com/nimh-sfim/fc_introspection/tree/main/notebooks/S13_NBS_prepare.ipynb): this notebook prepares all inputs necessary to run NBS based on the separation of scans that we have obtained during the initial analysis of the experiential data. It prepares data for two different NBS runs. One, in which we do not take into account that there are multiple scans per subject. This was used in some original analyses, but it is now outdated, as ignoring subject identity is not necessarily the best way to go. A second one in which do take into account subject identity. This second NBS analysis is the one we report on the manuscript.

Once you run this notebook you need to:

1.1. Run NBS for the different contrasts, as instructed in the notebook. Do not forget to save the models.

1.2. Run the ```matlab/NBS2BrainViewer.m``` script to transform the models from .mat to .txt so that the following notebooks can read them. This might change in the future, as we could also load the models back into python using the loadmat functions from scipy.

2. [```S14_NBS_view```](https://github.com/nimh-sfim/fc_introspection/tree/main/notebooks/S14_NBS_view.ipynb): we use this notebook to explore the NBS models. This notebook can generate Circos plots and the network-level summary matrices presented in the figures.

3. [```CONN_NBS_IndividualContrast_onBrain```](https://github.com/nimh-sfim/fc_introspection/tree/main/matlab/CONN_NBS_IndividualContrast_onBrain.m): this MATLAB script used CONN to generate Glass Brain views of the connections surviving the NBS contrast.

4. [```S15_NBS_Literature_Search_Results```](https://github.com/nimh-sfim/fc_introspection/tree/main/notebooks/S15_NBS_Literature_Search_Results.ipynb): this notebook creates the boxplots that we use to compare our NBS results to those from prior literature.