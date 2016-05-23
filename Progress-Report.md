* 2016-04-23
    * Modules working on: the whole network of a separate baseline system based on  Ming Tan, Cicero dos Santos, Bing Xiang & Bowen Zhou. 2015 for comparison
    * Job Done
        * Tried Arch 1.0 
            * Reshape 100x100 input data to 10000 
            * Left:
                * Dense(200, activation='tanh', input_dim=10000)
　　　　　       * Reshape((1,200))
                * Convolution1D(10, 3)
                * Activation('relu')
            * Right:   
                * Dense(200, activation= 'tanh', input_dim=10000))
                * Reshape((1,200))
                * Convolution1D(10, 3)
                * Activation('relu')
            * Merge([LEFT,RIGHT], mode='cos', dot_axes=1))
            * Lambda(lambda x: 1-x))
        * Output fr Arch 1.0
            * Getting "theano.function was asked to create a function computing outputs given certain inputs, but the provided input variable at index 2 is not part of the computational graph needed to compute the outputs: lambda_1_target.
            * Loss: NAN
 * Tried Arch 1.1     
            * Reshape 100x100 input data to 10000     
            * Left:    
                * Dense(200, activation='tanh', input_dim=10000)    
　　　　　       * Reshape((1,200))    
                * Convolution1D(10, 3)    
                * Activation('relu')    
            * Right:   
                * Dense(200, activation= 'tanh', input_dim=10000))    
                * Reshape((1,200))    
                * Convolution1D(10, 3)    
                * Activation('relu')    
            * Merge([LEFT,RIGHT], mode='cos', dot_axes=1))    
            * Lambda(lambda x: 1-x))    
        * Output fr Arch 1.0        
            * Getting "theano.function was asked to create a function computing outputs given certain inputs, but the provided input variable at index 2 is not part of the computational graph needed to compute the outputs: lambda_1_target.    
            * Loss: NAN    


* 2016-04-17
    * Modules working on: Input layer of a separate baseline system based on  Ming Tan, Cicero dos Santos, Bing Xiang & Bowen Zhou. 2015 for comparison
    * Job Done
        * Splitting sentences into words using Kuromoji
        * Creating a word2vec model of the whole wiki
    * Outstanding/Ongoing Tasks
        * Getting distribution of sentence length to determine input layer dimension

* 2016-03-17
    * Modules working on: Answer Generation
    * Job done
        * Success with Training a Classifier Using Sentences from Documents Retrieved by Paragraphs with best Lucene Score (answers of 29 questions out of a total of 800 can be found in all sentences in these documents)
        * Success with Ranking the Sentences and Obtaining Accuracy of the Best One Sentence (answers of 12 questions out of the ceiling 29 can be obtained from the best sentence for each question)
    * Outstanding/Ongoing Tasks
        * Train More Classifiers Using Sentences from Documents Retrieved by Sections/Pages
        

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
 
