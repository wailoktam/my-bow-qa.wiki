* 2016-03-11
    * Modules working on: Answer Generation
    * Job done
        * Creating Training Data Including Feature Values for Every Sentence
        * Failed to Solve Problem with Libsvm Producing Different Result When Turning On Probabilities
        * Training with Spark by Sample Code
    * Outstanding/Ongoing Tasks
        * Rank Sentences by Obtaining Probabilities from Classification by Spark SVM
        

* 2016-03-07
    * Modules working on: Answer Generation
    * Job done
        * Creating index of sentences
    * Outstanding/Ongoing Tasks
        * Found strange result when getting probabilities from libsvm using experiment data
        * Comparing codes come with textbook using sample data from textbook with my revision of the codes running on experiment data
        * Cleaning sentences for being used as filter when searching (needed for getting lucene score of sentences)  


* 2016-02-26
    * Modules working on: Answer Generation
    * Job done
        * Getting libsvm to output probabilities instead of labels
    * Outstanding/Ongoing Tasks
        * Retrieving sentences containing answers



* 2016-02-19
    * Modules working on: Document Retrieval
    * Job done
        * evaluation by average precision @ k and mean reciprocal rank implemented
        * result of evaluation uploaded to wiki
        * now possible to retrieve sentences with the best proximity score
    * Outstanding/Ongoing Tasks
        * reevaluate the approach of treating a whole page as a document
        * indexing still running on server



* 2016-02-09
    * Job done
        * wiki revamped
    * Outstanding/Ongoing Tasks
        * rework evaluation methods for comparing experiment results  
            * now able to obtain recall of documents but number of all relevant documents too large for some answers, thus giving very low recall
 
