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

### Validation Review Updates:

The code provided a set of reviews as an input to validate the performance and corresponding accuracy of the model built. The input reviews identified in the code are:

![Intial input reviews made available in the source code](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Code_Snippets/Initial_Input_Reviews.PNG)

The input reviews have been updated as identified below to understand and evaluate the performance of the model.

![Updated validation reviews to evaluate model's performance](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Code_Snippets/Input_Reviews_Updated.PNG)

## Performance Analysis:
The performance of sentiment analysis done on text-based data is evaluated using 2 parameters a viz.
* Threshold factor
* Input review updates

We analyze how each of the above factors have impacted the performance and accuracy of the sentiment analysis helping us understand and identify the optimal factor(s) enabling in the derivation of the most optimal results.

### Analysis of Threshold Updates:

* Threshold factor = 0.8:

![Accuracy of classifier at threshold of 0.8](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Results/Source%20Code/Classifier_Accuracy.PNG)

* Threshold factor = 0.7:

![Accuracy of classifier at threshold of 0.7](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Results/Threshold_0.7/Classifier_Accuracy_0.3Test.PNG)

* Threshold factor = 0.5:

![Accuracy of classifier at threshold of 0.5](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Results/Threshold_0.5/Classifier_Accuracy.PNG)

When the train and test data is split in the ratio 80:20, the model performs with an accuracy of '0.735'. It reduces slightly to be 0.72 when the ratio is revised as 70:30. However, when the ratio of data split is further reduced to 50:50, the performance of the model begins to improve with an accuracy of 0.811.

The results reveal that the model provides the most optimum results when the split ratio does closer to the ratio 60:40. We understang that there may be a slight over-fitting of the data leading to decrease in the performance of the model, which gets better when the splitting of data is large.

### Analysis of Updated Review Input:

* Initial input reviews:

![Accuracy of updadted reviews at threshold of 0.8](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Results/Updated_Review/Classifier_Accuracy.PNG)

* Updated validation reviews input:

![Accuracy of updated reviews at threshold of 0.5](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Results/Updated_Review_Threshold_0.5/Classifier_Accuracy.PNG)

The analysis of the accuracy using varying input reviews reveal the model built is robust and the accuracy of the model remains intact irrespective of the change in the input used for reveiws.

## Top 10 Words Analysis:

A combination of varying words are obtained as a result of identifying the top 10 words as follows.

* Threshold factor of 0.8 on original data:

![Top 10 words of original data at 0.8 threshold factor](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Results/Source%20Code/Top%2010%20Words.PNG)

* Threshold factor of 0.7 on original data:

![Top 10 words from original data at 0.7 threshold factor](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Results/Threshold_0.7/Top_10_Words.PNG)

* Threshold factor of 0.5 on original data:

![Top 10 words from original data at 0.5 threshold factor](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Results/Threshold_0.5/Top_10_Words.PNG)

* Threshold factor of 0.8 on updated data:

![Top 10 words from updated data at 0.8 threshold factor](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Results/Updated_Review/Top_10_Words.PNG)

* Threshold factor of 0.5 on updated data:

![Top 10 words frrom updated data at 0.5 threshold factor](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Results/Updated_Review_Threshold_0.5/Top_10_Words.PNG)

Analysing the above results reveal that the top words identified at varying threshold factor varies to a major extent. However, there does exist a few words that belong to the top category at different threshold factors. These words have the most impact on the data set and the resulting analysis.

## Prediction Analysis:

The prediction of the sentiment either positive or negative associated with individual data point is predicted as follows.

* Threshold factor of 0.8 on original data

![Prediction analysis of original data at 0.8 threshold factor](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Results/Source%20Code/Prediction%20Analysis.PNG)

* Threshold factor of 0.7 on original data

![Prediction analysis on original data at 0.7 threshold factor](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Results/Threshold_0.7/Prediction_Analysis.PNG)

* Threshold factor of 0.5 on original data

![Predcition analysis on original data at 0.5 thrreshold factor](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Results/Threshold_0.5/Prediction_Analysis.PNG)

* Threshold factor of 0.8 on updated data

![Prerdcition analysis on updated data at 0.8 threshold factor](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Results/Updated_Review/Prediction_Analysis.PNG)

* Threshold factor of 0.5 on updated data

![Prediction analysis on updated data at 0.5 thrreshold factor](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_10/Results/Updated_Review_Threshold_0.5/Prediction_Analysis.PNG)

## References:
* Material made available in the class
* https://www.youtube.com/watch?v=R9ERlUgvgwM&list=PLea0WJq13cnAfCC0azrCyquCN_tPelJN1