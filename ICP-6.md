## Introduction:
The in-class assignment # 6 focuses on the application of Latent Dirichlet Allocation (LDA) technique on textual data resulting in topic modeling (analysis). 

## Objectives:
The in class pogramming involves the following tasks to be accomplished.
* Identify text data which may be in the form of reviews, description and so on.
* Perform topic modeling (analysis) from the data set extracted.
* Analysis of the impact of LDA on topic modeling for varying number of topics and/or number of words to be used.

## Data Used:
The data set used is associated with the reviews of an e-commerce business selling women's clothing. The data set has been obtained from Kaggle, an open-source data base available in the market.

[Women's Clothing E-commerce Reviews](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_6/Womens%20Clothing%20E-Commerce%20Reviews.csv)

## Latent Dirichlet Allocation (LDA) Analysis:
LDA is a statistical technique to identify topics from given text-based data set. It helps one to identify list of topics derrived from a corpus of text data. The LDA process involves 3 basic steps in general.
* Determine the number of topics to be derived and the number of words to be used for analyzing the topic assignment from the given data set (corpus of documents).
* Assign each word within each document to one of the topics listed randomly. Note that the topic may not be accurate for the word, but it is not be accounted for at this step.
* Analyze each word's occurrence within each document from the corpus and assign it to an appropriate topic from the list of topics determined to which it closely relates to. Note that the topic assigned to the word in the previous step may change in this step.

## Source Code:
The code used to generate the prominent topics from the data set used is presented in the link below.

[LDA_Reviews_Analysis_Code](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_6/LDA_Text_Analysis.py)

## Results:

![Women's Clothing E-Commerce Review input data](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_6/Results/Women%20Clothing%20E-commerce%20Reviews/Input_Read.PNG)

![Tokenized identified](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_6/Results/Women%20Clothing%20E-commerce%20Reviews/Tokenize_Reviews.PNG)

![Top # topics identified](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_6/Results/Women%20Clothing%20E-commerce%20Reviews/Topic_Composition.PNG)

![Similarity analysis of topic modeling](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_6/Results/Women%20Clothing%20E-commerce%20Reviews/Similarity_Score.PNG)

## LDA Topic Visualization:
### Case 1: 
* No. of Topics Identified: 7
* No. of Words Used: 4

![LDA analysis when incorporating 7 topics using 4 words](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_6/Results/Women%20Clothing%20E-commerce%20Reviews/7Topics_4Words.PNG)

### Case 2: 
* No. of Topics Identified: 10
* No. of Words Used: 6

![LDA analysis when incorporating 10 topics using 6 words](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_6/Results/Women%20Clothing%20E-commerce%20Reviews/10Topics_6Words.PNG)

### Case 3: 
* No. of Topics Identified: 5
* No. of Words Used: 5

![LDA analysis when incorporating 5 topics using 5 words](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_6/Results/Women%20Clothing%20E-commerce%20Reviews/5Topics_5Words.PNG)

## Impact of Varying No. of Topics/Words:
Based on the random selection of varying number of topics and/or words reveals that careful selection of these values is essential, else may lead to underfitting. The reason is when more number of topics/words assigned when small documents or corpus containing limited data is used, the topics tend to overlap each other more leading to improper distinction or identification of unique, more prominent topics.

## References:
* Material made available in the class
* Wikipedia
* Google search
* Kaggle.com