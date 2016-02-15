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

![overallsystem](https://cloud.githubusercontent.com/assets/12331528/13040299/e4b1f35e-d3ed-11e5-8407-2c7b0b6d0dda.jpg)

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




