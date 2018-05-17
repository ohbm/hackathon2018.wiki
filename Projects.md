## Welcome to the Hackathon2018 wiki!
Please submit your projects here!


### Neuroimaging Through The Years
*Submitted by Tim van Mourik*

Every neuroimaging student has probably come across the picture of neuroimaging methods in the spatiotemporal resolution plane, after [Sejnowski et al](https://www.nature.com/articles/nn.3839.pdf).

![](https://media.nature.com/m685/nature-assets/neuro/journal/v17/n11/images/nn.3839-F1.jpg)

This famously shows the scope of different neuroimaging techniques from 1980 to 2014. In this project, I would like to animate this process. Either by means of interactive graphics (along [these](https://plot.ly/python/animations/) lines) or via an Illustrator/Photoshop script to make an animated gif. The idea is to automatically generate the animation based on a (to-be-created) database of papers that pinpoint the corners of rectangles. This way, the animation is automatically updated when data is added.
* Primary goals:
  1. Come up with a way to stucture a mini database with the relevant information
  2. Find a way to animate the relevant information
  3. Get from 1. to 2.
* Secondary goals:
  * Find a small set of papers that define corner points of some methods and populate the database
  * Annotate the visualisation, i.e. either have the papers pop up or make them clickable

### Nipype/Porcupine annotation and categorisation
*Submitted by Tim van Mourik*

I've written a visual programming interface to Nipype, [Porcupine](https://timvanmourik.github.io/Porcupine/). It is in part meant to make MRI analysis a lot easier for the novice user, but there is one big problem: Nipype nodes (or a)
At the moment, all Nipype nodes are available, but they have the same untransparent names (e.g., `fsl.BET`) of the original function. It would be great if instead, the nodes could be organised by functionality instead. 
* Primary goals:
  1. Find a way to collect relevant metadata from Nipype nodes. [Relevant to Nipype]
  2. List the nodes in an 'order by category' panel in Porcupine. [Relevant to Porcupine]
* Secondary goals:
  1. An annotation of this kind would be equally useful for the Nipype documentation. Some 'browse by category' functionality would be a welcome addition to the docs.
* Stretch goals (or separate project):
  1. Include snippets of text for some functions in order to automatically generate methods sections


### Autism Connectome Analysis 
*Submitted by Varun Kumar* 

#### Theoretical Motivation: 
Autism Spectrum Disorder (ASD) is a neurodevelopmental disorder characterized by deficits in social communication and social interaction, and by restrictive repetitive patterns of behaviours. ASD heterogeneity is huge, symptom severity varies from severe impairment to mild impairment, and from requiring substantial support to requiring support. Consequently, a categorical approach and a behavioural assessment of the ASD core symptoms fail to detect ASD subjects in the upper spectrum. ASD subjects with mild impairments are susceptible of a misdiagnosis or a late diagnosis. 

#### Aim: 
This project aims to find a functional connectivity based *biomarker* that can use a resting state fMRI scan for the following 2 purposes: 
1. To predict the severity scores such as - ADOS Total Score or SRS Score using these biomarkers. 
2. Trying to cluster the subjects into separable groups using the available phenotypic scores and those connectivity biomarkers and to discover multiple subtypes to which an autistic individual can belong to.  
For this we will use resting state fMRI scans from ABIDE.  

#### Research Design: 
1. Employing a seed based functional connectivity analysis approach to build the connectome. 
2. Finding group level differences in functional connectivity between autistic and healthy subjects. 
3. Using those differences for the purpose of subject clustering or severity score prediction. 

#### Code Development (Python):   
Using nipype and scikit learn/nilearn to do the following: 
1. Making a preprocessing pipeline using nipype. 
2. Building functional connectivity maps. 
3. Using scikit learn/ nilearn to  for clustering subjects and predicting severity scores 

#### Calling all the Neuroscientists and Programmers: 
It would be great if neuroscientists join this project as they know about brain anatomy and can hypothesize what brain connections might be impaired in Autism as a disorder of social communication. They  can help in deciding which seed regions to focus on and inspect. They can also help in interpreting the results. 
Also, everyone can benefit a lot from programmers by learning efficient coding practices. 

It's a great opportunity for both to come together and learn from each other. 


### Title: Anomaly detection from time-series fMRI data of schizophrenia patients.

#### Submitted by Indranath Chatterjee

#### Background and Purpose of the Project: 
Anomaly detection from the time-series fMRI data is an active area of research. The fMRI data comprises 3-D brain scans acquired over time. Each voxel of the 3-D brain volume contains a value denoting the signal intensity at a particular time for a certain task performed by the subject. Schizophrenia is a serious mental disorder that affects different regions of the brain, often involving hallucinations and delusions. Detecting the anomaly in temporal data and identifying the activated voxels will help to reduce the features for the diagnosis of schizophrenia. Currently, techniques like GLM and ICA are used to detect the voxel activity and to reduce the data by removing the time variable. Identification of affected regions in schizophrenia may help us understand the condition and effect of disorder better and may also assist in deciding the line of treatment. 

#### The objectives of the Project: 
1) To find the relevant voxel having a significant change in activation.
2) Developing a fast and simple tool for dimension reduction.
3) Statistical analysis based feature selection for task-related fMRI data without giving prior information about 
   task details.

#### The Plan of Work: 
The fMRI data of schizophrenia patients and healthy controls performing auditory oddball (AUD) task, openly available at FBIRN phase II data repository will be used in this project. Each subject’ data consist of four runs of AUD task. Mean and median-based statistical methods will be applied voxel-wise on the data of each subject, identifying the relevant voxels activated across their time course. Discrete wavelet transform may be applied voxel-wise to the fMRI time-series signals to detect outliers. The detection of outliers will help us to understand the nature of activation of the voxel, and the activated voxels may be selected as the relevant features to be fed into the classifier. The mean and median-based method may work better in terms of accuracy classifying the healthy and schizophrenia subjects when compared to features selected by standard GLM approach. To implement the project, tools like Matlab or Python will be used for coding, SPM8 will be used for GLM, and MriCro/ MANGO for visualization of the brain image.

#### Benefit to the Community: 
To the best of my knowledge, till date, there is no study performed on time-series fMRI data involving schizophrenia patients for outlier detection to select activated voxels that helps in the classification task. This project will throw light on the recent research on time-series analysis of task-related fMRI data and may act as an alternative option to the standard GLM approach to convert 4-D fMRI data into a 3-D statistical parametric map volume.

### Model And Estimate The Influence of The Physiological Activity On BOLD Signal from Task fMRI

## **MOTIVATION:**

As physiology activity, mainly including the cardiac and respiratory activity, has already being proposed to constitute as a big part of the noise for the BOLD fMRI signal (for review, see *Bulte & Wartolowska, 2017*), it is important to look its effects more precisely with an emotion or emotion regulation task. Therefore, in the project, I would like to find out the role of physiological activity on BOLD signal by taking a task fmri dataset addressing the emotion regulating brain as an example. 

## **OBJECT:**

In the project, the data-set comes from my own fMRI study (as an example), which addresses the repeated effects of two emotion regulation strategies in the brain. In this fMRI study, the respiration and heart rate activity were recorded simultaneously. To be noticed, this study was already pre-registered in the open science framework https://osf.io/. My previous idea was to regard the physiology activity as noise for the task related BOLD signal. As indicated in the preregistered report, I will regress them out in the first level to specify my GLM model. However, some researches argued that physiology activity plays also a vital role in emotional responses. It would be highly possible that we also regress out the task-related signal if we regress out the physiology influence in the first level. The aim is to work out a framework to decode the influence of the physiological activity in BOLD signal with a task fMRI. 

## **PLAN:**

## A possible framework
1. Step one

   * Model (use RETROICOR, RVT, HRV) the physiological activity with PhysIO toolbox 

   * Aim: Read in the physiological activity, the pre-processing, and the noise modeling 

2. Step two

   * Estimate (via tSNR) the modeling: clarify the influence of cardiac activity and the respiratory activity on BOLD signal
   * Aim: Make sure that noise correction (via SPM GLM) is done by only regressing out the noisy part of the physiological activity; separate the signal and noise from the physiological activity

3. Step three

   * Use the physiological activity (the signal part) as parametric modulator in the GLM model
   * Aim: to estimate cardiac and respiratory activity related  neural correlates during emotion regulation more precisely
 
## **SIGNIFICANCE**

I think my project is of general interest for people who are doing fMRI studies, both on resting state and task fMRI. As physiology activity has already been proposed to constitute as a big part of the noise for the BOLD signal, it is really important to look its effects more precisely with an emotion or emotion regulation task. Considering researchers nowadays have collected more often the physiology data during their fMRI scanning, I think my project will stimulate a lot of ideas about how to deal with the physiology activity, which will provide some new insights into the field of neuroscience, not to mention that this project can add more values about open science.

#### **Calling all the Neuroscientists and Programmers: **
The crucial part for this project is step two. It would be great if neuroscientists who are working on the similar topics and programmers who know a lot about modeling join the current project. It's a great opportunity to sit-together and work for science! 

Model And Estimate The Influence of The Physiological Activity On BOLD Signal from Task fMRI

## **MOTIVATION:**

As physiology activity, mainly including the cardiac and respiratory activity, has already being proposed to constitute as a big part of the noise for the BOLD fMRI signal (for review, see *Bulte & Wartolowska, 2017*), it is important to look its effects more precisely with an emotion or emotion regulation task. Therefore, in the project, I would like to find out the role of physiological activity on BOLD signal by taking a task fmri dataset addressing the emotion regulating brain as an example. 

## **OBJECT:**

In the project, the data-set comes from my own fMRI study (as an example), which addresses the repeated effects of two emotion regulation strategies in the brain. In this fMRI study, the respiration and heart rate activity were recorded simultaneously. To be noticed, this study was already pre-registered in the open science framework https://osf.io/. My previous idea was to regard the physiology activity as noise for the task related BOLD signal. As indicated in the preregistered report, I will regress them out in the first level to specify my GLM model. However, some researches argued that physiology activity plays also a vital role in emotional responses. It would be highly possible that we also regress out the task-related signal if we regress out the physiology influence in the first level. The aim is to work out a framework to decode the influence of the physiological activity in BOLD signal with a task fMRI. 

## **PLAN:**

## A possible framework
1. Step one

   * Model (use RETROICOR, RVT, HRV) the physiological activity with PhysIO toolbox 

   * Aim: Read in the physiological activity, the pre-processing, and the noise modeling 

2. Step two

   * Estimate (via tSNR) the modeling: clarify the influence of cardiac activity and the respiratory activity on BOLD signal
   * Aim: Make sure that noise correction (via SPM GLM) is done by only regressing out the noisy part of the physiological activity; separate the signal and noise from the physiological activity

3. Step three

   * Use the physiological activity (the signal part) as parametric modulator in the GLM model
   * Aim: to estimate cardiac and respiratory activity related  neural correlates during emotion regulation more precisely
 
## **SIGNIFICANCE**

I think my project is of general interest for people who are doing fMRI studies, both on resting state and task fMRI. As physiology activity has already been proposed to constitute as a big part of the noise for the BOLD signal, it is really important to look its effects more precisely with an emotion or emotion regulation task. Considering researchers nowadays have collected more often the physiology data during their fMRI scanning, I think my project will stimulate a lot of ideas about how to deal with the physiology activity, which will provide some new insights into the field of neuroscience, not to mention that this project can add more values about open science.

#### **Calling all the Neuroscientists and Programmers: **
The crucial part for this project is step two. It would be great if neuroscientists who are working on the similar topics and programmers who know a lot about modeling join the current project. It's a great opportunity to sit-together and work for science! 


### [Your project here!]