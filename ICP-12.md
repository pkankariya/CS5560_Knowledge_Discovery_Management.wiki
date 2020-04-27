## Introduction:
The in-class assignment # 12 focuses on random sample analysis with the management of class imbalance associated with the data.

## Objectives:
The in class pogramming involves the following tasks to be accomplished.
* Evaluation of the performance of the source code made availkable to analyze the spam data associated with classes 'ham' and 'spam'.
* Identify a new class ratio using under sampling and over sampling of the data.
* Analyze the performance of the model usign the varying class ratios.

## Data:
The spam data used for the analysis comprises of textual data in the form of reviews that may be either 'ham' or 'spam'. The text reveiws related data is made available in .csv format.

[Spam reviews text data](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_12/spam.csv)

## Code Analysis:
The source code made available in the class performs random analysis.

[Random sampling](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_12/RandomSampleAnalysis.py)

The code made available is revised by the application of the concepts of unde sampling and ove sampling to analyze its impact of the performance of the text analysis.

### Under-sampling Code Update:

![Under sampling of text data](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_12/Code%20Snippets/Under%20Sampling.PNG)

### Over-sampling Code Update:

![Over sampling of text data](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_12/Code%20Snippets/Over%20Sampling.PNG)

## Ham-Spam Ratio:
The ratio of text data based on the type of random sampling done is reflected as follows.

![Random Sampling](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_12/Results/HamVsSpam%20Random%20Sampling.png)

![Under Sampling](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_12/Results/HamVsSpam%20Under_Sampling.png)

The class ratio obtained using under sampling of the data is reflected as follows.

![Under sampling data ratio](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_12/Results/Under%20Sampling%20Data.PNG)

![Over Sampling](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_12/Results/HamVsSpam%20Over_Sampling.png)

The class ratio obtained using over sampling of the data is rreflected as follows.

![Over sampling data ratio](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_12/Results/Over%20Sampling%20Data.PNG)

## Epoch & Perfomance Analysis:

### Random Sample Analysis:

* Epoch analysis of random samples:

![Random sample based epoch analysis](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_12/Results/Epoch%20Analysis.PNG)

* Performance analysis of random samples:

![Random sample performance analysis](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_12/Results/Performance%20Analysis.PNG)

### Under Sample Analysis:

* Epoch analysis of under samples:

![Over sampling epoch analysis](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_12/Results/Under_Sampling%20Epoch%20Analysis.PNG)

* Performance analysis of under samples:

![Under sampling perfomance analysis](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_12/Results/Under_Sampling%20Performance%20Analysis.PNG)

### Over Sample Analysis:

* Epoch analysis of over samples:

![Under sample epoch analysis](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_12/Results/Over_Sampling%20Epoch%20Analysis.PNG)

* Performance analysis of over samples:

![Over sample performance analysis](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_12/Results/Over_Sampling%20Performance%20Analysis.PNG)

## Result Analysis:

Based on the analysis of the number of epochs executed before the model stops analysis along with the accuracy obtained by themodel's performance, the following outcome is obtained.
* Random sample analysis requires 6 epoch runs to obtain an optimal perfomance of the model with an accuracy of 98.8%, along with a loss amounting to 0.039.
* Under sample analysis requires 7 epoch runs to obtain an optimal pefromance of the model with an accuracy of 96.7 %, along with a loss amounting to 0.105.
* Over sample analysis rerquires 5 epoch runs to obtain an optimal performance of the model with an accuracy of 98.8%, along with a loss amounting to 0.0341.

Analyzing the results obtained, it is evident that for the given spam data set, over sampling resolves the issue of class imbalance yeilding the maximum accuracy with minimum epoch runs resulting in efficient performance of the model.

## References:
* Material made available in the class
* Google search