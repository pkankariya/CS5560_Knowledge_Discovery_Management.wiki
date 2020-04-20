## Introduction:
The in-class assignment # 11 focuses on performing classification analysis using neural networks on a data set of the user's choice.
 
## Objectives:
The in class pogramming involves the following tasks to be accomplished.
* Identify and load data set to be used for the purpose of classification.
* Identify the accuracy of the neural network model derived using the concept of classification.
* Describe the components of the data set incuding the feature predictors and target variables (image assocaited to the features).
* Identify and analyze the hyper-parameters used along with their significance and use.
* Analysis of the learnings resulting from the process.

## Source Code Analysis:

The source codes to perform CNN analysis using auto-encoding on the 'mnist' data set.

[CNN analysis on mnist data set](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_11/CNN.py)

[Autoencoding analysis](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_11/Autoencoders.py)

## Dataset Description:

The data set used is the "fashion mnist" data that encompasses a collection of images of various forms of fashion clothing, footwear and accessories used by men and women. These include the following.
* T-shirrt (top)
* Trouserr
* Pullover
* Sandal
* Bag
* Dress
* Coat
* Shirt
* Sneaker
* Boot

## CNN Analysis of Fashion Data:

The CNN process of classification using neural networks requires the following steps in general.
* Identify the data set to be used and load/read the same either from the local machine or from an online resource.
* Identify the feature predcitors "x" (components comprising of the images) and target "y" (class name) variables from the data set.
* Split the data set into training and test sets to be used for building and validating the CNN model.
* Normalize the data set and reshape the images within as required appropriately.
* Define and compile the model to be used along with the various parameters associated with the same.
* Train the model defined using the training set identified.
* Validate the results obtained from the training of the model using the test data using the accuracy calcluated.
* Graphs of loss and accuracy may be generated to understand the performance of the model in a better fashion.
* Also, random images from the data set may be generated to understand the kind of data present within the data set used.

### Loading Data:

The fashion-related data is directly uploaded using the 'mnist' module of keras library.

![Loading and reading the fashion data set used](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_11/Code%20Snippets/Load%20Fashion%20Data.PNG)

Once the data is loaded, it is important to define the class labels associated with each of the unique data element.

![Defining class labels associated with the data set](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_11/Code%20Snippets/Class%20Labels.PNG)

### Read Random Data:

The type of data present within the data set is viewed in a random order to ensure and help understand the kind of data being dealt with is per the requirements.

![Randomly accessing data points from the data set](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_11/Code%20Snippets/Image%20View.PNG)

* Random image 1 - "Boot":

![Boot](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_11/Results/Fashion%20Analysis%20Results/randomImage1.png)

* Random image 2 - "T-shirt":

![T-shirt](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_11/Results/Fashion%20Analysis%20Results/randomImage2.png)

* Random image 3 - "T-shirt" (top):

![T-shirt](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_11/Results/Fashion%20Analysis%20Results/randomImage3.png)

* Random image 4 -"Dress":

![Dress](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_11/Results/Fashion%20Analysis%20Results/randomImage4.png)

* Random image 5 - "":

![T-shirt](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_11/Results/Fashion%20Analysis%20Results/randomImage5.png)

### Original v/s Processed Data:

The images' comparison o

## Performance of CNN Model:

The parameters that enable the understanding and analysis of the performance of the model built are accuracy and loss associated with the same.

### Accuracy:

The accuracy of the model helps us understand the model's robustness. It enables the user to understand the efficiency of the model's performance. 

### Loss:

The loss identified in the model helps the user identify the amount of error (irreplaceable) associated to the model built.

## References:
* Material made available in the class
* https://www.youtube.com/watch?v=R9ERlUgvgwM&list=PLea0WJq13cnAfCC0azrCyquCN_tPelJN1