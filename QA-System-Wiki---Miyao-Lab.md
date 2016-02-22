# Ultimate Goal 

* build a deep question answering system 

# Plan for Development   

1. build a baseline system with simple shallow techniques for comparison
1. exhaust all shallow techniques first in the first version
1. further apply deep techniques to improve performance 

# System Architecture 

## Baseline System

![flowchart](https://cloud.githubusercontent.com/assets/12331528/13040692/aecafca4-d3f2-11e5-8591-148a76795147.jpg)

1. Use the default query parser for Japanese comes with the Lucene search engine library, which just does the following simple things:
    * break a question into words by its morphology analyzer
    * remove stopwords
    * pass the remaining words to search as terms 
1. Treat one wiki page as a single document
1. Search for 10 documents with all the terms applying no weight to any of them
1. Pass the titles of the 10 documents as the answers of the questions supplied

## System Under Development

![overallsystem](https://cloud.githubusercontent.com/assets/12331528/13041167/1a0ff67c-d3f8-11e5-9e67-87fc679796ae.jpg)

1. Parse the question with a natural language parser ([Jigg](https://github.com/mynlp/jigg)) that identifies the topic word and the head verb in the question and pass this information together with the output of the default query parser to search

1. Consider the following alternatives as a document when indexing:
   * section
   * paragraph

1. Mix the output of the default query parser and the natural language parser used by assigning weights to head verbs and topics different from those assigned to other terms

1. Same as the baseline system for the moment

1. Collect the following information from documents as features for training a classifier
    * which paragraph it is
    * how close the search terms are to each other in a sentence contained in a document
    * what score the lucene search engine gives it

1. Discard some of the titles 

# Experiment Results

## Treating Pages/Sections/Paragraphs as Documents

### Evaluate by Matching Titles to Answers


| **Doc** | Paragraph |Paragraph |Section |Section | Page |
| --- | --- | --- | --- | --- | ---|
| **Answer** | Section Title | Page Title | Page Title  | Section Title| Page Title |
| **Precision** | 0.44 | 1.05 | 1.41 | 0.83 | 1.21 |
| **Recall** | 4.08 | 8.81 | 11.1 | 6.51 | 10.27 |

### Evaluate by Matching Content to Answers 

| **Doc** | Page | Section | Paragraph | 
| --- | --- | --- | --- |
| **Precision@10** | 25.41 | 15.05 | 9.81 | 
| **Mean Reciprocal Rank** | 0.44 | 0.28 | 0.21 | 

#### Precision@K when Treating Pages as Documents 

![figure_3](https://cloud.githubusercontent.com/assets/12331528/13209607/1e67677a-d969-11e5-9779-7b8c15857e57.png)

#### Precision@K when Treating Sections as Documents 

![figure_2](https://cloud.githubusercontent.com/assets/12331528/13132839/c4057966-d639-11e5-8114-2bd907c40373.png)

#### Precision@K when Treating Paragraphs as Documents 

![figure_1](https://cloud.githubusercontent.com/assets/12331528/13132777/2f910502-d639-11e5-8d51-126cef0011b7.png)











# garbage to clean up
* finding alternative answers by normalization  
*parsing retrieved documents and construct semantic repr for each sentences such that the whole doc becomes a list of relations between semantic entities  
*search by semantic classes  
*if semantic search too difficult, try rewriting questions into a general noun that is the superclass of the answer and see how it works. ie. When is the Meiji Restoration? -> The time of Meiji Restoration

   

## Minute for Meeting

[Minute for Bug Report Meeting on 2015/10/16](https://github.com/mynlp/qa/wiki/Minute-for-Bug-Report-Meeting-on-2015-10-16)  


## Log for Development

[Experimenting with Different Boost Values for Parts of Questions ](https://github.com/mynlp/qa/wiki/First-Experiment-with-Boosting-Topic-and-Head-Verb)  
[Checking where Answers appear in Docs ](https://drive.google.com/open?id=0B8nyZJ0K27ThUjlzRVBJXzdKZk0)  
[Creating Classifiers for Identifying Features Useful for Extracting Docs Containing Answers] (https://github.com/mynlp/qa/wiki/Creating-Classifiers-for-Identifying-Features-Useful-for-Extracting-Docs-Containing-Answers) 

## Reports

[Statistics of Locations of Answers in Wiki Documents ](https://github.com/mynlp/qa/wiki/Statistics-of-Locations-of-Answers-in-Wiki-Documents)  




