#Experimenting with Searching Different Indices(Sect Index Para Index) and Using Different Titles(Page Title Sect Title) as Answers

* Common Experiment Setup
    * total questions: 800
    * total_answers: 1209.000000      
    * average answers per question: 1.511250          
    * non-zero type questions: 716
    * answerable count (indicated in question data) : 726.000000
    * Boost for Topic:1      
    * Boost for Head Verb:1  
    * Boolean Operators: All Should 

*Common Evaluation Setup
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

**1. Experiment #4**
    *** Setup    **
       *** Search Sect Index     **
       *** Answer by Page title    **

    *** Result**
       *** precision: 0.014125    **
       *** recall: 0.110961    **
       *** found in titles: 100.000000    **
       *** found in docs: 535.000000  **
        **non-zero type precision: 0.014944  **
       *** non-zero type recall: 0.121128  **


