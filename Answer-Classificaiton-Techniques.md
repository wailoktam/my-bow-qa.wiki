# Technique 1:        
##    Preprocessing        

    For each type of question (who, where, when):        
    1. Get all nes of the appropriate type (person for who, location for where and time for when) from the whole corpus/training data        
    2. For each ne:     
          1. loop over all question-answer pairs and do the following:    
              1. replace the question word of the appropriate type with it    
              2. calculate the cosine similarity between the question and its answer sentence    
          2. sum up the cosine similarities obtained from all qa pairs     
    3. Select one ne which results in the best cosine similarities over all pairs of the same type   
    4. Make a control data set by taking from the training set only question answer pairs of this type     
    5. Make an experiment data set by replacing the question word in questions in 4 by the ne in 3    

##   Training

    For each type of question (who, where, when):        
    1. Train and Evaluate with the control data created for its type during step 4 of the preprocessing stage    
    2. Train and Evaluate with the experiment data created for its type during step 5 of the preprocessing stage    

#Technique 2:    
##    Preprocessing
    For each type of question (who, where, when):    
    1. Get all nes of the appropriate type (person for who, location for where and time for when) from the whole corpus/training data    
    2. For each ne, 
          1. loop over all answer noun phrase and do the following:    
              1. calculate the cosine similarity between the ne and the answer noun phrase    
          2. sum up the cosine similarities obtained from all answer noun phrases of the same type    
    3. Select one ne which results in the best cosine similarities over all answer noun phrases of the same type     
    4. Make a control data set by taking from the training set only question answer pairs of this type  (same as in technique 1)    
    5. Make an experiment data set by replacing the question word in questions in 4 by the ne in 3 (same as in technique 1)    

##   Training

   For each type of question (who, where, when):    
    1. Train and Evaluate with the control data created for its type during step 4 of the preprocessing stage (same as in technique 1)    
    2. Train and Evaluate with the experiment data created for its type during step 5 of the preprocessing stage (same as in technique 1)   
    