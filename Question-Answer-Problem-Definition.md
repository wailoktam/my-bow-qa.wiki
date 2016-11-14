We restrict our discussion to factoid questions only, excluding non-factoid questions that demand for inference and yes/no questions   

Q(uestion) A(nswering) by Common Sense = what we should aim at:        
    * Input: a large set of unstructured documents     
    * Output: a noun phrase     

QA based on TRECQA and recognized by ACL as [state-of-the-art](https://www.aclweb.org/aclwiki/index.php?title=Question_Answering_(State_of_the_art)) = document classification:
    * Arch: 
        * 2 N(eural) N(etworks)
        * one accepts the question embedding
        * the other accepts the answer embedding
        * merged together by a similarity function as loss function
        * output two classes: match or no match
    * Input: a unique subset of candidate documents (spoken of as "answer") for each question
    * Output: one of the documents


QA based on QA and recognized by ACL as state-of-the-art = document classification:
    * Input: a unique subset of candidate documents (spoken of as "answer") for each question
    * Output: one of the documents

