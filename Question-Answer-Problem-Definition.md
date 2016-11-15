We restrict our discussion to factoid questions only, excluding non-factoid questions that demand for inference and yes/no questions   

Q(uestion) A(nswering) by Common Sense = what we should aim at:        
* Input: a large set of unstructured documents     
* Output: a noun phrase     

QA based on TRECQA and recognized by ACL as [state-of-the-art](https://www.aclweb.org/aclwiki/index.php?title=Question_Answering_(State_of_the_art)) = document classification:
* Arch ([dos Santos 2016](https://arxiv.org/abs/1602.03609)):     
    * 2 stacks of N(eural) N(etworks) 
    * one accepts the question embedding
    * the other accepts the answer embedding
    * merged together by a similarity function as loss function
    * output one of two classes: match or no match
* Input: a unique subset of candidate documents (spoken of as "answer") for each question
* Output: one of the documents


QA based on StanfordQA = reading comprehension:
* Arch ([Xiong 2016](https://arxiv.org/pdf/1611.01604v1.pdf)) :
    * After passing thru an attention model,input(question and document) concatenated
    * 1 stack of NN 
    * last stack    
       1. max pooling network
           * input: prev estimated start, prev estimated end, current state of last stack
           * output: estimated start
       2. max pooling network
           * input: estimated start fr 1, prev estimated end, current state of last stack
           * output: estimated end
     * output two positions in the given document
* Input: a single document (spoken of as "context") for each question
* Output: a fragment of the document
* Figure: 
![](https://cloud.githubusercontent.com/assets/12331528/20294185/9ebf45ca-ab3f-11e6-8458-6d7f1acc48a3.jpg)

Conclusion    
* Real QA = QA by Common Sense 
* = Document Classification -> Reading Comprehension (The documented classified as a match would be used as the input for reading comprehension)

