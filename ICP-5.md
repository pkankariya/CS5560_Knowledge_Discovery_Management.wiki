## Introduction:
The in-class assignment # 5 focuses on the approaches involving changing and transforming the text data along with developing a word2vec model using a spark program. 

## Objectives:
The in class pogramming involves the following tasks to be accomplished.
* Identify 5 abstracts of text data to be used as 5 individual input files in text format.
* Identification of top TF_IDF words from the data set used.
* Identification of top TF-IDF words on the processed input data resulting from lemmatization.
* Identification of top TF-IDF words on the processed input data resulting from n-gram.
* Spark program reading a data set finding W2V (word2vec) synonyms fo the top TF-IDF words obtained, along with the same without NLP, lemmatization and n-grams.
* Analysis of the spark program results.

## Data Used:
The data set used has been obtained through extraction of abstracts of 5 different research papers saved in the form of '.txt' (text) file.

[Input File # 1](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/input_1.txt)

[Input File # 2](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/input_2.txt)

[Input File # 3](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/input_3.txt)

[Input File # 4](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/input_4.txt)

[Input File # 5](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/input_5.txt)

## TF_IDF:
Term Frequency - Inverse Document Frequency, a weighting factorr used in the information retrieval process identifying the importance of a word associated to a document in a collection of corpus.

[TF_IDF](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/TF_IDF.py)

![TF_IDF_Output](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/Results/Source%20Results/TF_IDF.PNG)

## Word2Vec:
Word2Vec is a word embedding process involving a 2-layered neural network used to build a vector space to project the words sharing common contexts in a common space.

[Word2Vec](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/Word2Vec.py)

![Word2Vec_Output](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/Results/Source%20Results/Word2Vec_Similarity_Score.PNG)

## NGram:
NGram is an analytical technique for computation of linguistics. It represents 'n' terms in a contiguous sequence from text corpus. On the basis of application, it may comprise of phonemes, syllables, letters, words or base pairs.

[NGram](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/N_gram.py)

![NGram_Output](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/Results/Source%20Results/Ngrams.PNG)

## Analysis Code:

### TF_IDF Analysis:

[TF_IDF analysis using the input data in raw form](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/TF-IDF_Analysis_WithoutNLP.py)

[TF_IDF analysis using Lemmatization](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/TF-IDF_Analysis_Lemmatization.py)

[TF_IDF analysis using Ngram](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/TF-IDF_Analysis_NGrams.py)

### Word2Vec Analysis:

[Word2Vec analysis using the input data in raw form](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/Word2Vec_Without_NLP.py)

[Word2Vec analysis using Lemmatization](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/Word2Vec_Lemmatization.py)

[Word2Vec analysis using Ngram](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/Word2Vec_NGrams.py)

## Results Obtained:

### TF_IDF Analysis Results:

![Feature identification using TF_IDF analysis on input data in raw form](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/Results/TF_IDF/Feature%20identification%20using%20TF-IDF.PNG)

![Feature identification using TF_IDF analysis through Lemmatization process](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/Results/TF_IDF/Feature%20identification%20using%20TF-IDF%20via%20Lemmatization.PNG)

![Feature identification using TF_IDF analysis through Ngram process](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/Results/TF_IDF/Feature%20identification%20using%20TF-IDF%20via%20Ngram.PNG)

### Word2Vec Analysis Results:

![Similarity score of Word2Vec analysis on input data in raw form](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/Results/Word2Vec/Word2Vec_Similarity_Input.PNG)

![Similarity score of Word2Vec analysis using Lemmatization process](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_5/Results/Word2Vec/Word2Vec%20_Similarity_via_Lemmatization.PNG)

## References:
* Material made available in the class
* Wikipedia
* Google search