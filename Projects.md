# BrainHack Toronto Projects

Projects are heart of the hack! Let us know about what you are thinking of doing at BrainHack this year!

Please include:
* a few sentences about your project
* your name and the names of your project's team
  * include your brainhack.slack.com handle if you have one!
* let us know if you need anything from us!

Need inspiration? Some examples of previous BrainHack projects are posted on [brainhack.org](http://www.brainhack.org/). Or check out some project for last years Brainhack Toronto 2017 projects [here](https://github.com/CAMH-SCWG/brainhack_TO_2017) Note: those with ongoing BrainHack Projects are certainly welcome to re-pitch them here as well! Please speak a little to what aspects of the project you plan to focus on during BrainHack Global 2018.

After suggesting a project. Use discount code "PROJECTPITCH" to receive free registration to the event! **Note:** some of our seasoned BrainHackers have decided to give up their free registration prize so that more can be available this year! **Therefore, the "PROJECTPITCH" discount is still available for use!**


### PROJECT: **neuropredict** : easy and comprehensive assessment of biomarker accuracy
Team : [Pradeep Reddy Raamana](https://github.com/raamana), and Everyone interested (please add your name here).

Description: [check here](https://github.com/raamana/neuropredict/blob/master/README.rst)

Code : [check here](https://github.com/raamana/neuropredict)

Ideas for contribution : [check here](https://github.com/raamana/neuropredict/blob/master/CONTRIBUTING.md)

Areas of interest: _deep learning_ and general machine learning (classification, cross-validation), biomarker accuracy, ROC analysis, significance testing, file formats, visualization, user experience and Python.

### PROJECT: Thalamocortical neural field models of EEG data in tensorflow

Team Members:  John Griffiths, Rabiya Noori, Daniel Park, Jeremie Lefebvre, Ayda Ghahremani [please add your name if you're interested!]

The aim of this project is to implement a relatively simple physiological model of macro-scale neural dynamics generating EEG signals in tensorflow. 

*Objectives:*

- Implement (in python) the robinson thalamocortical neural field model (spectral-domain variant)  
- make jupyter notebook widgets for interactively exploring depandence of model outputs on parameter values  
- Implement model fitting & parameter estimation using `tensorflow` / `scipy.optimize` / `scikit.optimize`  
- Derive mathematically the equivalent analytic spectral form for an alternative model formulation (with wilson-cowan equations) 
 

The github repository for this project is [here](https://github.com/Lefebvrelab/SpectralNeuralModels). See [here](https://github.com/Lefebvrelab/SpectralNeuralModels/blob/master/scratch/robinson_spectral_model_notes.ipynb) for some initial notes and code sketches.

*We are looking for additional recruits with experience and/or interest in: `python`, `tensorflow`, `neurophysiological modelling`, and `M/EEG data analysis`.* 



### PROJECT: Quasi Periodic Pattern extraction code in Python.
 
Team Members: Sadia Shakil [please add your name if you're interested!]

Description: Quasi periodic patterns (QPPs) were discovered by Dr. Shella keilholz group and are studied to understand the neural basis of functional connectivity in intrinsic brain functionality. This project will code its algorithm in Python. The project will also look at the contribution of QPPs by finding the functional connectivity before and after the regression of these patterns. Mainly, QPP code already available in MATLAB by Dr. Keilhoz’s group will be converted to Python.

### PROJECT : **VisualQC** : easy and comprehensive quality control of neuroimaging data

Team : [Pradeep Reddy Raamana](https://github.com/raamana), and Everyone interested (please add your name here).

Description: [check here](https://github.com/raamana/visualqc/blob/master/README.rst)

Code : [check here](https://github.com/raamana/visualqc)

Ideas for contribution : [check here](https://github.com/raamana/visualqc/blob/master/CONTRIBUTING_IDEAS_SUGGESTIONS.rst)

Areas of interest: neuroimaging (various modalities: functional and structural), machine learning (outlier detection), quality control, image processing (quality metrics), visualization, user experience and Python.


### PROJECT: Converting Partial Least Squares (PLS) Software from Matlab to Python

Team Members: Amanda Easson, John Griffiths [please add your name if you're interested!]

Description: The partial least squares (PLS) software that was developed by Dr. Randy McIntosh and colleagues at the Rotman Research Institute at Baycrest is currently implemented in Matlab. The aim of this project is to convert the PLS functions to Python. The core PLS functions have already been converted to Python; thus, during the Toronto Brainhack, we will work on converting the other functions to Python and writing additional scripts and tutorials to teach the neuroscience community how to use PLS and visualize their results. 




### PROJECT: Cog psych experiments with Muse EEG for NeuroBRITE 

Team Members: John Griffiths, Derek Beaton, Amanda Easson  [please add your name if you're interested!]

NeuroBRITE is an outreach program run by the Rotman Research Institute at Baycrest, with the aim of introducing final year high school students to cognitive neuroscience and scientific computing. Students will design, conduct, and analyze EEG-based psychological experiments on the theme of cognitive ageing.

The aim of this brainhack project is to develop two parts of the NeuroBRITE curriculum:

1.  Implementation + testing of several cog psych experimental paradigms in the areas of memory, executive function, and perception for use with muse EEG. 

2. Development of didactic introductory+intermediate material for students and teachers. 

For 1), stimulus presentation and experiment control will be psychopy-based, building off the excellent examples in [muse-lsl](https://github.com/alexandrebarachant/muse-lsl) python library. Off-line data analyses shall be implemented using a combination of Python and R tools. 


### PROJECT: MARINeR: Multivariate analysis and resampling inference for neuroimaging in R.

Team Members: Jenny Rieck, Derek Beaton, [Perhaps you?!]

Description: Our goal with MARINeR is to have a comprehensive neuroimaging multivariate analysis package in R. Currently we have started development of some of the core parts of the package: imaging file I/O, analysis engine (generalized singular value decomposition), specific analyses (e.g., PCA), and some minimal aspects of preprocessing (e.g., detrending). For BrainHack Global TO 2018 we have the following goals:

1. Finish file I/O

2. A completed version of principal components analysis

3. A completed version of two types of partial least squares (mean-centered/discriminant, and standard). 

All code is in R or dependent on R packages that interface with other languages (e.g., Rcpp, reticulate). Package development and progress can be seen here: https://github.com/derekbeaton/MARINeR

If you're interested in helping or learning more about R, neuroimaging, and multivariate analyses just find us at BrainHack or let us know on the following brainhack Slack channels: #brainhack-toronto, #bhg-rstats, #mariner


### PROJECT: NeurosynthRecommendR: A semantic analysis and recommendation engine for fMRI literature based on Neurosynth.

Team Members: [Fahd Alhazmi](http://github.com/fahd09), Derek Beaton, [Perhaps you?!]

We analyzed the [multivariate semantic structure of abstracts in Neurosynth](https://onlinelibrary.wiley.com/doi/abs/10.1002/hbm.24038) and found that there are six primary domains of the functional neuroimaging literature, each with their own preferred reported brain regions. All of the code is available [here](https://github.com/fahd09/neurosynth_semantic_map). One of the features we developed was a [recommendation engine](https://neurosanity.shinyapps.io/NeurosynthRecommendR/), that allows for the exploration of the fMRI literature. We are hoping to extend this work in a variety of ways:

* Broader search to incorporate more of the neuroscience and psychology literature

* Allow for more advanced semantic analyses through the use of full terms and n-grams

* Create a prediction module which suggests where a new paper was submitted to or should be submitted

* Update and add features to the recommendation interface (e.g., tabular output instead of a download)



### PROJECT: Brainlab's pipeline for lesion segmentation and volumetrics (HyperMatter)

Team Members: Maged Goubran, Hassan Akhavein, Edward Entiri 

* Sub acute ischemic stroke segmentation
* White matter hyperintensities segmentation
* Brain extraction and cerebellum removal
* Hippocampal segmentation
* Ventricle segmentation
* Volumetrics

### PROJECT: Polygenic Cell-type enrichment tester

Team Members: Leon French, Derek Howard

The goal of this project is to build a tool that will test if a given set of genes are specifically expressed in a transcriptomically defined mouse nervous system cell-type. This will leverage new single cell data from the Linnarson lab (Zeisel et al., 2018, https://www.biorxiv.org/content/early/2018/04/06/294918). We will build this in R as a Shiny web app. 

