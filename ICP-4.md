## Introduction:
The in-class assignment # 4 focuses on the processes of Relative Distributed Dataset (RDD) related "Transformations" and "Actions".

## Objectives:
The in class pogramming involves the following tasks to be accomplished.
* Read the data set provided into data format of RDD.
* Transform the RDD data using various different functions.
* Perform actions on the transformed or RDD data.

[RDD Transformations & Actions](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/Code%20Snippets/RDD_Transformations%26Actions.PNG)
![RDD Transformations & Actions](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/Code%20Snippets/RDD_Transformations%26Actions.PNG)

## Data Used:
The data set used has been made available in 'csv' format comprising of the following features associated with each data point.
* Customer ID
* Gender
* Senior Citizen
* Partner
* Dependents
* Tenure
* Phone Service
* Multiple Lines
* Internet Service
* Online Security
* Online Backup
* Device Protection
* Tech Support
* Streaming TV
* Streaming Movies
* Contract
* Paperless Billing
* Payment Method
* Monthly Charges
* Total Charges
* Churn

![Data.csv](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/data.csv)

## Transformations:
There are several transformations made based on the data set made available. The following transformation operations were performed. The code applied to transform the data is:

![RDD Transformations](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/Code%20Snippets/RDD_Transformations.PNG)

Following are the various transformations applied on the data set.

* ### GroupBy
  Group the data based on the feature 'Contract' available within the data set.
[Group data based on 'Contract' ](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/Results/Transform1_GroupBy.PNG)

![Grouping data based on the feature 'Contract"](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/Results/Transform1_GroupBy.PNG)

* ### OrderBy
  Arrange the data set in an order based on the type of 'Internet Service' used by the customers.
[Order data using type of 'Internet Service'](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/Results/Transform2_OrderBy.PNG)

![Ordering data using the feature 'Internet Service'](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/Results/Transform2_OrderBy.PNG)

* ### Distinct
  Identify any disctinct, unique data points available within the data set based on the features set.
[Distinct data points identified](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/Results/Transform3_Distinct.PNG)

![Distinct elements within the data set identified, if any](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/Results/Transform3_Distinct.PNG)

## Actions:
There are serveral actions perfomed on the data set based on the transformations used to arrange the data elements as desired. The code applied to perform varrying actions on the data is:

![RDD Actions](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/Code%20Snippets/RDD_Actions.PNG)

* ### Collect
  Results in the collection of all the data elements available within the data set.
[Collect data points present within the data set](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/Results/Action1_CollectData.PNG)

![Collecting all data points frrom the csv data file](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/Results/Action1_CollectData.PNG)

* ### Count
  Identifies the total number of data points available within the data set.
[Count number of data points present within the data set](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/Results/Action2_CountDataPoints.PNG)

![Counting the total number of data points available within the data set](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/Results/Action2_CountDataPoints.PNG)

* ### Take(n)
  Extracts 'n' number of data points from within the entire data set.
[Extracting first 'n' data points from entire data set](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/Results/Action3_Take(N)DataPoints.PNG)

![Extracting 'n' number of data points from the entire data set](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_4/Results/Action3_Take(N)DataPoints.PNG)

## References:
* https://github.com/chartbeat-labs/textacy/issues/173
* https://www.nltk.org/howto/wordnet.html
* https://pypi.org/project/stanford-openie/
* Google search