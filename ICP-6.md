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

Below is the original review data set provided in the class to perform LDA.

[Reviews_General](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_6/reviews.csv)

## Latent Dirichlet Allocation (LDA) Analysis:
LDA is a statistical technique to identify topics from given text-based data set. It helps one to identify list of topics derrived from a corpus of text data. The LDA process involves 3 basic steps in general.
* Determine the number of topics to be derived and the number of words to be used for analyzing the topic assignment from the given data set (corpus of documents).
* Assign each word within each document to one of the topics listed randomly. Note that the topic may not be accurate for the word, but it is not be accounted for at this step.
* Analyze each word's occurrence within each document from the corpus and assign it to an appropriate topic from the list of topics determined to which it closely relates to. Note that the topic assigned to the word in the previous step may change in this step.

## Code:
### Source Code:
The original code made available to help understand the concept of LDA is as follows.

[LDA_Source_Code](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_6/LDA_Model.py)

## Analysis Code:
The code used to generate the prominent topics from the data set used is presented in the link below.

[LDA_Reviews_Analysis_Code](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_6/LDA_Text_Analysis.py)

## References:
* Material made available in the class
* Wikipedia
* Google search
* Kaggle.com