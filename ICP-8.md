## Introduction:
The in-class assignment # 8 focuses on building ontology using 'Protege' from the triplets extracted using random abstracts used as the input.

## Objectives:
The in class pogramming involves the following tasks to be accomplished.
* Identify two or more abstracts from any paper of your choice.
* Extract triplets from the abstracts identified and read as input as the source for ontology.
* Create an ontology using Protege using the triplets identified resulting in the listing of unique predicates, unique subjects and unique objects.
* Visual presentation of the ontology built using VOWL.

## Abstract Identification:
The initial step of the process involves identification and collection of random abstracts of a topic of user's interest.

[Literature Abstract 1](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_8/Abstracts/Abstract-1.txt)

[Literature Abstract 2](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_8/Abstracts/Abstract-2.txt)

Alternatively, abstracts have also been identified and extracted for the area of 5G networks. The data collected is stored in text format.

[5G Abstract 1](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_8/AbstractsPK/abstract1.txt)

[5G Abstract 2](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_8/AbstractsPK/abstract2.txt)

## Triplet Extraction:
The abstract collected are used to identify the triplet present within the data. The triplets may present themselves in the format "predicate(subject, object)". 

### Code Analysis:
The triplets have been extracted using standard text processing modules available within the deep-learning libraries.

[Extraction of triplets from a couple of abstracts derived from research papers or other text documents](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_8/TripletExtraction.py)

Alternatively, triplets have also been identified using the Stanford Core NLP text processing technique.

[Extraction of triplets uisng Stanford Core NLP](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_8/TripletExtraction_CoreNLP.py)

### Result of Triplets Extracted:
Triplets extracted from the various text abstracts are identified as follows.

![Triplets extracted from novel literature abstracts](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_8/Results/Triplets%20Identified.PNG)

![Triplets obtained from 5G research abstracts](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_8/Results/5G%20Results/Triplets%20Identified.PNG)

## Ontolgoy:
Using the triplets extracted, an ontology is generated helping with visual understanding and interpretation of the results and the context of the text data being analyzed.

![Ontology creation from triplets identified using the novel literature data](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_8/TripletExtractionAnalysis.owl)

![Ontology of novel literature text analysis](https://github.com/pkankariya/CS5560_Knowledge_Discovery_Management/blob/master/ICP_8/Ontology%20Generated.PNG)

## References:
* Material made available in the class
* https://www.youtube.com/watch?v=R9ERlUgvgwM&list=PLea0WJq13cnAfCC0azrCyquCN_tPelJN1