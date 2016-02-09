#Classification Using Paragraph Number, Lucene Score, Proximity Score as Features

* Common Experiment Setup
    * total questions: 800
    * total_answers: 1209.000000
    * average answers per question: 1.511250
    * non-zero type questions: 716
    * answerable count (indicated in question data) : 726.000000
    * Boost for Topic:1      
    * Boost for Head Verb:1  
    * Boolean Operators: All Should 
    * Document: Paragraph

* Common Evaluation Setup
    * evaluate by a match between any word in a document and one of the correct answers         
        * precision = documents actually containing one of the answers and classified as relevant / all documents (out of those retrieved by the questions) classified as relevant for containing one of the answers
        * recall = documents actually containing one of the answers and classified as relevant / all documents (out of those retrieved by the questions) actually containing one of the answers 

1. Experiment #1
    * Setup 
        * Weight for Class 1 = 50   
        * Weight for Class 0 = 10   
        * Features: proximity, lucene score, para# from top, section para#     

    * Result   
        * cross evaluation accuracy 0.9014285714285715      
        * tp:27.0      
        * fp:105.0      
        * fn:90.0      
        * precision:0.20454545454545456      
        * recall:0.23076923076923078      
        * f:0.2168674698795181      
        * testing accuracy 0.805  

2. Experiment #2
    * Set Up
        * Weight for Class 1 = 60   
        * Weight for Class 0 = 10   
        * Features: proximity, lucene score, para# from top, section para#     

    * Result
        * cross evaluation accuracy 0.8838571428571429   
        * tp:62.0   
        * fp:316.0   
        * fn:55.0   
        * precision:0.164021164021164   
        * recall:0.5299145299145299   
        * f:0.25050505050505045   
        * testing accuracy 0.629   

1. Experiment #3
    * Setup
        * Weight for Class 1 = 70   
        * Weight for Class 0 = 10   
        * Features: proximity, lucene score, para# from top, section para#     

    * Result
        * cross evaluation accuracy 0.8545714285714285   
        * tp:87.0   
        * fp:444.0   
        * fn:30.0   
        * precision:0.1638418079096045   
        * recall:0.7435897435897436   
        * f:0.2685185185185185   
        * testing accuracy 0.526   

1. Experiment #4
    * Setup
        * Weight for Class 1 = 80   
        * Weight for Class 0 = 10   
        * Features: proximity, lucene score, para# from top, section para#     

    * Result
        * cross evaluation accuracy 0.7817142857142857   
        * tp:97.0   
        * fp:562.0   
        * fn:20.0   
        * precision:0.1471927162367223   
        * recall:0.8290598290598291   
        * f:0.25000000000000006   
        * testing accuracy 0.418   
   
1. Experiment #5
    * Setup
        * Weight for Class 1 = 80   
        * Weight for Class 0 = 10   
        * Features: lucene score, para# from top, section para#

    * Result
        * cross evaluation accuracy 0.6501428571428571
        * tp:72.0
        * fp:371.0
        * fn:45.0
        * precision:0.16252821670428894
        * recall:0.6153846153846154
        * f:0.2571428571428571
        * testing accuracy 0.584 

1. Experiment #6
    * Setup
        * Weight for Class 1 = 90   
        * Weight for Class 0 = 10   
        * Features: lucene score, para# from top, section para#

    * Result
        * cross evaluation accuracy 0.5058571428571429
        * tp:92.0
        * fp:499.0
        * fn:25.0
        * precision:0.155668358714044
        * recall:0.7863247863247863
        * f:0.2598870056497175
        * testing accuracy 0.476 

1. Experiment #7
    * Setup
        * Weight for Class 1 = 100   
        * Weight for Class 0 = 10   
        * Features: lucene score, para# from top, section para#

    * Result
        * cross evaluation accuracy 0.4248571428571429
        * tp:102.0
        * fp:584.0
        * fn:15.0
        * precision:0.14868804664723032
        * recall:0.8717948717948718
        * f:0.25404732254047324
        * testing accuracy 0.401

1. Experiment #8
    * Setup
        * Weight for Class 1 = 100   
        * Weight for Class 0 = 10   
        * Features: para# from top
    * Result
        * cross evaluation accuracy 0.5041428571428571
        * tp:80.0
        * fp:492.0
        * fn:37.0
        * precision:0.13986013986013987
        * recall:0.6837606837606838
        * f:0.23222060957910018
        * testing accuracy Success 0.471 

1. Experiment #9
    * Setup
        * Weight for Class 1 = 90   
        * Weight for Class 0 = 10   
        * Features: para# from top

    * Result
        * Cross evaluation accuracy 0.546
        * tp:72.0
        * fp:406.0
        * fn:45.0
        * precision:0.1506276150627615
        * recall:0.6153846153846154
        * f:0.2420168067226891
        * testing accuracy 0.549 
 
1. Experiment #10
    * Setup
        * Weight for Class 1 = 80   
        * Weight for Class 0 = 10   
        * Features: para# from top
    * Result
        * cross evaluation accuracy 0.5915714285714285
        * tp:45.0
        * fp:239.0
        * fn:72.0
        * precision:0.15845070422535212
        * recall:0.38461538461538464
        * f:0.22443890274314215
        * testing accuracy 0.689 

1. Experiment #11
    * Setup
        * Weight for Class 1 = 70   
        * Weight for Class 0 = 10   
        * Features: para# from top
    * Result
        * cross evaluation accuracy 0.6792857142857143
        * tp:35.0
        * fp:180.0
        * fn:82.0
        * precision:0.16279069767441862
        * recall:0.29914529914529914
        * f:0.21084337349397592
        * testing accuracy 0.738 

1. Experiment #12
    * Setup
        * Weight for Class 1 = 60   
        * Weight for Class 0 = 10   
        * Features: para# from top
    * Result
        * cross evaluation accuracy 0.7431428571428571
        * tp:15.0
        * fp:122.0
        * fn:102.0
        * precision:0.10948905109489052
        * recall:0.1282051282051282
        * f:0.11811023622047244
        * testing accuracy 0.776 

1. Experiment #13
    * Setup
        * Weight for Class 1 = 100   
        * Weight for Class 0 = 10   
        * Features: section para#
   * Result
        * cross evaluation accuracy 0.6685714285714286
        * tp:60.0
        * fp:313.0
        * fn:57.0
        * precision:0.16085790884718498
        * recall:0.5128205128205128
        * f:0.24489795918367346
        * testing accuracy 0.63 

1. Experiment #14
    * Setup
        * Weight for Class 1 = 90   
        * Weight for Class 0 = 10   
        * Features: section para#
    * Result
        * cross evaluation accuracy 0.6715714285714286
        * tp:60.0
        * fp:310.0
        * fn:57.0
        * precision:0.16216216216216217
        * recall:0.5128205128205128
        * f:0.2464065708418891
        * testing accuracy 0.633 

1. Experiment #15
    * Setup
        * Weight for Class 1 = 80   
        * Weight for Class 0 = 10   
        * Features: section para#
    * Result
        * cross evaluation accuracy 0.6785714285714286
        * tp:60.0
        * fp:299.0
        * fn:57.0
        * precision:0.1671309192200557
        * recall:0.5128205128205128
        * f:0.25210084033613445
        * testing accuracy 0.644 

1. Experiment #16
    * Setup
        * Weight for Class 1 = 70   
        * Weight for Class 0 = 10   
        * Features: section para#, para# from top
    * Result
        * cross evaluation accuracy 0.7024285714285714
        * tp:43.0
        * fp:238.0
        * fn:74.0
        * precision:0.15302491103202848
        * recall:0.36752136752136755
        * f:0.21608040201005024
        * testing accuracy 0.688 



#Experimenting with Searching Different Indices(Sect Index/Para Index) and Using Different Titles(Page Title/Sect Title) as Answers

* Common Experiment Setup
    * total questions: 800
    * total_answers: 1209.000000      
    * average answers per question: 1.511250          
    * non-zero type questions: 716
    * answerable count (indicated in question data) : 726.000000
    * Boost for Topic:1      
    * Boost for Head Verb:1  
    * Boolean Operators: All Should 

* Common Evaluation Setup
    * evaluate by exact match between titles of pages or sections and correct answers         
        * precision = num of titles exactly the same as one of the answers provided for a question / 10 x question num
        * recall = num of titles exactly the same as one of the answers provided for a question / num of correct answers for all questions
  
 
    
1. Experiment #1
    * Setup
        * Search Para Index     
        * Answer by Page title    
    * Result  
        * precision: 0.010500  
        * recall: 0.088162  
        * found in titles: 78.000000  
        * found in docs: 325.000000  
        * non-zero type precision: 0.011313  
        * non-zero type recall: 0.096710

1. Experiment #2
    * Setup      
        * Search Para Index       
        * Answer by Sect title      
      
    * Result
        * questions: 800  
        * precision: 0.004375  
        * recall: 0.040833  
        * found in titles: 34.000000  
        * found in docs: 325.000000  
        * non-zero type precision: 0.004609  
        * non-zero type recall: 0.043529  

1. Experiment #3
    * Setup    
        * Search Sect Index     
        * Answer by Sect title    

   * Result  
       * precision: 0.008333  
       * recall: 0.065146  
       * found in titles: 57.000000  
       * found in docs: 535.000000  
       * non-zero type precision: 0.009032  
       * non-zero type recall: 0.071159  

1. Experiment #4
    * Setup    
       * Search Sect Index     
       * Answer by Page title    

    * Result
       * precision: 0.014125    
       * recall: 0.110961    
       * found in titles: 100.000000    
       * found in docs: 535.000000  
       * non-zero type precision: 0.014944  
       * non-zero type recall: 0.121128  

