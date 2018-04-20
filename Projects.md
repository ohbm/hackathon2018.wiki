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


### [Your project here!]