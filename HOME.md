![final4-version1_0](https://user-images.githubusercontent.com/11093676/29515653-9d39b3d6-8643-11e7-837b-adce0b3e43b3.png)

***

# Summary

* [About](#about)
* [How to use MGCOMP](#how-to-use-mgcomp)
* [Methodologies](#methodologies)
* [Visualizations](#visualizations)

# About

MGCOMP is a software with main objective to compare metagenomes. It provides different methodologies to realize the comparisons in which it is possible to chose different types of analyzes in each one of them. 

Each methodology has its procedures and its visualizations to arrive in specific results. So, the choice of methodology it depends on what results are expected from the comparison.

In this wiki we will explain about all the methodologies and their results, we also show how to use each one of them. 

Methodologies currently avaiable in MGCOMP 1.0:
* [Signature pattern cluster based in metagenomics and visualization analysis](#metagenomics-based-signature-pattern-cluster-and-visualization-analysis)

# How to use MGCOMP
To use the MGCOMP you need realize the following steps:
1. Go to the link [MGCOMP](https://vitorciriloaraujosantos.shinyapps.io/mgcomp/)

2. Import Data and click <strong>Upload data</strong> (You also can use the TEST dataset)
* Matrix of taxons
* Matrix of functions
* Matrix of metadata (optional)

3. Click <strong>Run processes</strong>. After the processes are finished, you will be redirect to the <strong>results tab</strong>

4. Go to <strong>tab results</strong>. In this tab there are two sub-tabs. 
- Summary sub-tab: Show the observation contigency table of taxons
- Plot sub-tab: There is a sub-tab called <strong>comparative plots</strong>. Actually, you will find three comparative plots there. You can choose the one that is best for the type of information you want to know. 

# Methodologies

## Metagenomics-based signature pattern cluster and visualization analysis

In this work we propose a pipeline to identify and compare signatures of metagenomas and correlate them with metadata. To be done these processes are manipulated a series of procedures and techniques of data mining, as filtering, selecting and clustering. As input to procedures and techniques were used abundance matrices of samples, that correspond to information of taxonomy, functional profile and metatada. These matrices pass to steps of pre-processing and processing  through of two consecutive steps of clustering to produce a new methodology to compare metagenomes, the first clustering of them is to create group of samples with similar functional profile. The second is using the taxonomy to create sub clusters of each group of samples. This way allows to realize a comparison from a new perspective, since they are used two types of information to get the results.  

Beside of clustering, the paper also proposes a new visualization of metagenomes comparison called <strong>Interactive Bubble Comparison</strong>. This visualization utilizes a interactivity provided by Javascript to create a comparison with more details of information without to remove the possibility to analyze the data through of general view. Some screenshoots of this visualization can be seen at [visualizatons section](#interactive-bubble-comparison) and one online example of it can be seen at our [shinyapps.io](#interactive-bubble-comparison)

# Visualizations
In this section it is possible to see some screenshots of visualizations avaiable in MGCOMP from the test datasets.  
## Interactive Bubble Comparison
![terceira_tela1](https://user-images.githubusercontent.com/11093676/28966657-d1b0426e-78ed-11e7-9edf-ae47b0c8cd2b.png)

![terceira_tela2](https://user-images.githubusercontent.com/11093676/28966751-46ef59ac-78ee-11e7-900d-c629a97f577d.png)

![terceira_tela3](https://user-images.githubusercontent.com/11093676/28967123-1603698a-78f0-11e7-89a9-5d52bac8da90.png)

![terceira_tela4](https://user-images.githubusercontent.com/11093676/28967139-26db88fa-78f0-11e7-947f-1980a995a00a.png)
***