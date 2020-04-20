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

## Performance of CNN Model:

The parameters that enable the understanding and analysis of the performance of the model built are accuracy and loss associated with the same.

![Accuracy v/s Loss](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_11/Results/Fashion%20Analysis%20Results/Accuracy%20vs%20Loss.PNG)

The CNN model provides us an accuracy of approximately 91% with an error (bias irreplaceable) of value 0.22.

### Accuracy:

The accuracy of the model helps us understand the model's robustness. It enables the user to understand the efficiency of the model's performance.

![Accuracy of CNN Model](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_11/Results/Fashion%20Analysis%20Results/Accuracy.png)

### Loss:

The loss identified in the model helps the user identify the amount of error (irreplaceable) associated to the model built.

![Loss of CNN Model](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_11/Results/Fashion%20Analysis%20Results/Loss.png)

## Parameters Used:

There are several parameters used in building the CNN model accounting for various different aspects. 

* num_filters
* filter_size 
* pool_size

### Hyperparameters:
They are the external parameters set by the operator of the neural network impacting the accuracy of the model. Some of the hyperparameters used in the CNN model are:

* Activation Function - "softmax": It helps to add non-linearity to the model being used. The softmax function helps with multi-class predictions.
* Number of Epochs - "50":  It denotes the number of times the training data will be introduced to the network to complete the training of the model. Trial-and-error helps to identify the number of epochs that may result in the optimal performance of the model as it detetriorates after the number of epochs reach a certain level.
* Hidden Layers - "None": Identifies the number of layers present within the input and output layers. Increase in the number of hidden layers helps with resolving the issue of underfitting the model.

## Results Analysis:

Based on the results of the accuracy and loss identified, we may conclude the model is robust and efficient given the parameters invovled. The number of epochs run equals to 50, which signifies the amount of time the datqa was processed to fine-tune the end-result minizing the loss and maximizing the accuracy of the model.

## References:
* Material made available in the class
* https://towardsdatascience.com/what-are-hyperparameters-and-how-to-tune-the-hyperparameters-in-a-deep-neural-network-d0604917584a
* https://missinglink.ai/guides/neural-network-concepts/hyperparameters-optimization-methods-and-real-world-model-management/
* Google search