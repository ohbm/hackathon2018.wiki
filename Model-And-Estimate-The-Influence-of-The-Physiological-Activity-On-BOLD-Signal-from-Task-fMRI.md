## **MOTIVATION:**

As physiology activity, mainly including the cardiac and respiratory activity, has already being proposed to constitute as a big part of the noise for the BOLD fMRI signal (for review, see *Bulte & Wartolowska, 2017*), it is important to look its effects more precisely with an emotion or emotion regulation task. Therefore, in the project, I would like to find out the role of physiological activity on BOLD signal by taking a task fmri dataset addressing the emotion regulating brain as an example. 

## **OBJECT:**

In the project, the data-set comes from my own fMRI study (as an example), which addresses the repeated effects of two emotion regulation strategies in the brain. In this fMRI study, the respiration and heart rate activity were recorded simultaneously. To be noticed, this study was already pre-registered in the open science framework https://osf.io/. My previous idea was to regard the physiology activity as noise for the task related BOLD signal. As indicated in the preregistered report, I will regress them out in the first level to specify my GLM model. However, some researches argued that physiology activity plays also a vital role in emotional responses. It would be highly possible that we also regress out the task-related signal if we regress out the physiology influence in the first level. The aim is to work out a framework to decode the influence of the physiological activity in BOLD signal with a task fMRI. 

## **PLAN:**

## A possible framework
1. Step one

   * Model (use RETROICOR, RVT, HRV) the physiological activity with ​PhysIO toolbox 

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

