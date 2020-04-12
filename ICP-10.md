## Introduction:
The in-class assignment # 10 focuses on performing and evalutating sentiment analysis applied on text data.

## Objectives:
The in class pogramming involves the following tasks to be accomplished.
* Execute the source code made available to understand the sentiment analysis being performed.
* Modify the train/test split ratio and observe the changes in the results and analyze the same.
* Update the validation reviews used to evaluate the performance of the model and provide the findings appropriately.

## Source Code Analysis:

The source code made available to perform sentiment analysis on text-based input in the form of reviews is as follows.

[Source code of text-based sentiment analysis](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Sentiment_Analysis.py)

### Threshold Analysis:

The 'threshold_factor' is used to identify the ration in which the data set is to be split for training and test purposes. The default threshold factor made available is '0.8' implying 80% data is used for training and 20% is used for test purposes.

![Threshold factor = 0.8 splitting the data into 80:20 train:test ratio](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Code_Snippets/Threshold_0.8.PNG)

The threshold has been updated to handle different combinations of traing/test data split to evaluate the impact in the performance of the model as defined below.

![Threshold factor = 0.7](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Code_Snippets/Threshold_0.7.PNG)

![Threshold factor = 0.5](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Code_Snippets/Threshold_0.5.PNG)

## References:
* Material made available in the class
* https://www.youtube.com/watch?v=R9ERlUgvgwM&list=PLea0WJq13cnAfCC0azrCyquCN_tPelJN1