This wiki contains information about:

[[A. Installation]]

Description of all the packages/software needed to run this code.

[[B. Dataset]]

Brief description of the dataset used in this work

[[C. Anat and Functional Pre-processing]]

Description of all notebooks and bash scripts involved in the pre-processing of the anatomical and functional scans. This section also includes information about which scans were discarded during pre-processing.

[[D. Atlas Preparation and FC Computation]]

Description of how to prepare the 400 Schaefer atlas for this project and how to compute static functional connectivity matrices per scan.

[[E. Exploration and Analysis of Experiential Data]]

We now move to the analysis of the introspective data that accompanies the resting-state scans. First, we explored the data in its original form. Next, we brought it into a 2D space using non-negative matrix factorization. Finally, we created group of scans based on this lower dimensional representation.

[[F. Statistical Differences in FC across groups]]

The second question we try to answer in this work is whether systematic differences in in-scanner thought patterns can yield significant differneces in FC. To do this, we rely on [Network-based Statistics](https://www.sciencedirect.com/science/article/pii/S1053811910008852?via%3Dihub) as implemented in the [NBS toolbox](https://www.nitrc.org/projects/nbs/).

[[G. Connectome Predictive Modeling]]

The third question we address here is what aspects of in-scanner experience if any, can be predicted from resting-state FC matrices. To do this, we rely on the [Connectome Predictive Modeling](https://www.nature.com/articles/nprot.2016.178) Framework.

[[H. Relationship to Everyday Traits]]

Once we answer the three key questions, we did some additional analyses to see whether everyday dispositional traits could explain our observations. For this, we analyze data from 21 behavioral surveys administered outside the scanner.

[[I. Project Structure ]]

This page contains a couple of tables that might help navigate the contents of the repo in a bit more organized way... at least that is the hope :)

[[J. Inputs/Outputs Per Notebook ]]

Here we list the primary inputs and outputs for each Notebook

