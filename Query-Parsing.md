# Experimenting with Boosting Topic and Head Verb During Query Parsing
* Common Experiment Setup
    * total questions: 800
    * total_answers: 1209.000000      
    * average answers per question: 1.511250          
    * non-zero type questions: 716
    * answerable count (indicated in question data) : 726.000000
* Common Evaluation Setup 
    * evaluate by exact match between titles of documents & correct answers         
        * precision = title of documents exactly the same as one of the answers provided for a question / 10 x question num
        * recall = title of documents exactly the same as one of the answers provided for a question / num of correct answers for all questions

1. Experiment #1
    * Setup
        * Boost for Topic:2  
        * Boost for Head Verb:2  
        * Boolean Operators: All Should   
    * Result
        * precision: 0.013875  
        * recall: 0.120244  
        * found in titles: 104.000000  
        * found in docs: 735.000000  
        * non-zero type precision: 0.014525  
        * non-zero type recall: 0.128864  

1. Experiment #2

    * Setup
        * Boost for Topic:2  
        * Boost for Head Verb:2  
        * Boolean Operators: Question Should/Topic Must/Head verb Must

    * Result
        * ZeroDivisionError

1. Experiment #3 
    * Setup 
        * Boost for Topic:2  
        * Boost for Head Verb:2  
        * Boolean Operators: Question Should/Topic Must/Head verb Should

    * Result
        * ZeroDivisionError

1. Experiment #4
    * Setup
        * Boost for Topic:10  
        * Boost for Head Verb:10  
        * Boolean Operators: All Should  
 
    * Result
        * precision: 0.013875  
        * recall: 0.120244  
        * found in titles: 104.000000  
        * found in docs: 735.000000  
        * non-zero type precision: 0.014525  
        * non-zero type recall: 0.128864  

1. Experiment #5
    * Setup
        * Boost for Topic:10
        * Boost for Head Verb:10
        * No Boolean Query

    * Result
        * precision: 0.013000
        * recall: 0.110244
        * found in titles: 97.000000
        * found in docs: 716.000000
        * non-zero type precision: 0.013547
        * non-zero type recall: 0.117691

1. Experiment #6
    * Setup
        * Boost for Topic:10  
        * Boost for Head Verb:1   
        * No Boolean Query

    * Result
        * precision: 0.012875  
        * recall: 0.109619  
        * found in titles: 96.000000  
        * found in docs: 722.000000  
        * non-zero type precision: 0.013547  
        * non-zero type recall: 0.118389  

1. Experiment #7
    * Setup
        * Boost for Topic:1  
        * Boost for Head Verb:1 
        * No Boolean Query

    * Result
        * precision: 0.012125  
        * recall: 0.102744  
        * found in titles: 90.000000  
        * found in docs: 702.000000  
        * non-zero type precision: 0.012709  
        * non-zero type recall: 0.110708  

1. Experiment #8

    * Setup
        * Boost for Topic:2  
        * Boost for Head Verb:1   
        * No Boolean Query
    * Result
        * precision: 0.012625  
        * recall: 0.107119  
        * found in titles: 94.000000  
        * found in docs: 726.000000  
        * non-zero type precision: 0.013268  
        * non-zero type recall: 0.115596 