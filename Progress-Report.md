2017-05-12 11:54:03 :: ----- testMixg -----
[====================]Top-1 Precision: 0.490196
Length: 255.000000
MRR: 0.662349
MAP: 0.654977
MRR (who): 0.713212
Length (who): 68.000000
MRR (when): 0.721875
Length (when): 16.000000
MRR (oth): 0.636553
Length (other): 171.000000
2017-05-12 11:54:31 :: ----- devMixg -----
[====================]Top-1 Precision: 0.451613
Length: 124.000000
MRR: 0.634501
MAP: 0.627758
MRR (who): 0.643889
Length (who): 30.000000
MRR (when): 0.694805
Length (when): 11.000000
MRR (oth): 0.623116
Length (other): 83.000000


 ----- devG -----
[====================]Top-1 Precision: 0.484127
Length: 126.000000
MRR: 0.642029
MAP: 0.640794
MRR (who): 0.710317
Length (who): 15.000000
MRR (where): 0.704482
Length (where): 17.000000
MRR (when): 0.621212
Length (when): 11.000000
MRR (oth): 0.619655
Length (other): 83.000000
2017-05-12 11:29:03 :: ----- testG -----
[====================]Top-1 Precision: 0.477366
Length: 243.000000
MRR: 0.654331
MAP: 0.638687
MRR (who): 0.690909
Length (who): 34.000000
MRR (where): 0.520887
Length (where): 22.000000
MRR (when): 0.788690
Length (when): 16.000000
MRR (oth): 0.651655
Length (other): 171.000000


* 2017-05-06 /tam
* trec qa OrigSet on tan 2015 (dev result):
   * Top-1 Precision: 0.756410
   * MRR: 0.851536
   * MAP: 0.784976
   * MRR (who): 0.939394
   * MRR (where): 0.944444
   * MRR (when): 0.897436
   * MRR (oth): 0.798217

* trec qa OrigSet on tan 2015 (test result):
   * Top-1 Precision: 0.640449
   * MRR: 0.759320
   * MAP: 0.712072
   * MRR (who): 0.625000
   * MRR (where): 0.881818
   * MRR (when): 0.664244
   * MRR (oth): 0.789389

* trec qa MixSet on tan 2015 (dev result):
    * Top-1 Precision: 0.730769
    * MRR: 0.829304
    * MAP: 0.783980
    * MRR (who): 0.876623
    * MRR (where): 1.000000
    * MRR (when): 0.938462
    * MRR (oth): 0.752063

* trec qa MixSet on tan 2015 (test result):
    * Top-1 Precision: 0.719101
    * MRR: 0.828525
    * MAP: 0.755468
    * MRR (who): 0.684524
    * MRR (where): 0.893939
    * MRR (when): 0.798246
    * MRR (oth): 0.848284





* 2017-05-06 /tam

* wiki qa OrigSet on tan 2015 (dev result):
    * Top-1 Precision: 0.460317
    * MRR: 0.632703
    * MAP: 0.632204
    * MRR (who): 0.642063
    * MRR (where): 0.713235
    * MRR (when): 0.704545
    * MRR (oth): 0.604996

* wiki qa OrigSet on tan 2015 (test result):
    * Top-1 Precision: 0.456790
    * MRR: 0.638041
    * MAP: 0.627552
    * MRR (who): 0.686800
    * MRR (where): 0.512500
    * MRR (when): 0.692187
    * MRR (oth): 0.639432


* wiki qa MixSet on tan 2015 (dev result):
    * Top-1 Precision: 0.532258
　　* MRR: 0.673940
    * MAP: 0.663290
    * MRR (who): 0.773651
    * MRR (when): 0.719697
    * MRR (oth): 0.631835
* wiki qa MixSet on tan 2015 (test result):
    * Top-1 Precision: 0.501961
    * MRR: 0.660382
    * MAP: 0.651627
    * MRR (who): 0.720437
    * MRR (when): 0.733929
    * MRR (oth): 0.629619













*2017-05-04 /tam



* trec qa MixSet on rao 2016 (dev result):
    * map score: 0.84564
    * mrr score: 0.90857
* trec qa MixSet on rao 2016 (test result):
    * who map score: 0.6602
    * who mrr score: 0.6604
    * where map score: 0.8668
    * where mrr score: 0.8818
    * when map score: 0.8061
    * when mrr score: 0.8947
    * map score: 0.8105
    * mrr score: 0.8702



*2017-05-02 /tam
 * wiki qa OrigSet on rao 2016 (dev result): 
     * map score: 0.68560
     * mrr score: 0.69450
 *  wiki qa OrigSet on rao 2016 (test result): 
     * map score: 0.6503
     * mrr score: 0.6650


*2017-04-30 /tam
   * wiki qa MixSet on rao 2016 (dev result): 
      * map score: 0.69472
      * mrr score: 0.70245
   * wiki qa Mixset on rao 2016 (test result): 
      * who map score: 0.7507
      * who mrr score: 0.7451
      * where map score: 0.7462
      * where mrr score: 0.7629
      * when map score: 0.6225
      * when mrr score: 0.62
      * map score: 0.6745
      * mrr score: 0.6852


* 2017-02-22 / namgi
  * adopting WSI into QA
    * candidate WSI embedding (new!) : http://lcl.uniroma1.it/nasari/
      * provide embedding file
      * not WSI methodology, but WSD (with babel/wordnet) methodology
      * better performance than WSI embeddings
    * adding multi-sense-embedding code into pairwise code
      * make multi sense embedding from GloVe & wikiQA data
      * now writing lua code for pairwise      
  * to do
    * run pairwise with multi sense embedding and see result 

* 2017-02-16 / namgi
  * adopting WSI into QA
    * main structure : https://github.com/jiweil/mutli-sense-embedding
      * written by java & python
      * normal embedding -> multi sense embedding codes exist
    * candiate WSI embedding
      * 1) https://github.com/jiweil/mutli-sense-embedding
        * main one
        * original paper : [Do Multi-Sense Embeddings Improve Natural Language Understanding](https://arxiv.org/abs/1506.01070)
      * 2) https://github.com/lopuhin/python-adagram
        * found at COLING2016, written by python
        * original paper : [Breaking Sticks and Ambiguities with Adaptive Skip-gram](https://arxiv.org/abs/1502.07257)
      * 3) https://github.com/YauhenMinsk/NP-MSSG
        * paper cited usually, written by scala, embedding download available
        * original paper : [Efficient Non-parametric Estimation of Multiple Embeddings per Word in Vector Space](https://people.cs.umass.edu/~arvind/emnlp2014.pdf)
      * 4) https://www.dmtk.io/word2vec_multi.html
        * paper cited usually, written by C++
        * original paper : [A probabilistic model for learning multi-prototype word embeddings](http://www.aclweb.org/anthology/C14-1016)
  * to do
    * create pipeline code to adopt structure into Wiki/TrecQA (Codekansas or Pairwise)
    * check candidate embedding code/file whether I have ability to be able to use it or not


* 2017-02-12 /tam
   * wiki qa full set on tan 2015 (dev result): 
      * Top-1 Precision: 0.460317
      * Length: 126.000000
      * MRR: 0.627223
      * MRR (who): 0.693056
      * Length (who): 15.000000
      * MRR (where): 0.655882
      * Length (where): 17.000000
      * MRR (when): 0.636364
      * Length (when): 11.000000
      * MRR (oth): 0.608244
      * Length (other): 83.000000
   * wiki qa full set on tan 2015 (test result): 
      * Top-1 Precision: 0.427984
      * Length: 243.000000
      * MRR: 0.615273
      * MRR (who): 0.632843
      * Length (who): 34.000000
      * MRR (where): 0.517659
      * Length (where): 22.000000
      * MRR (when): 0.660069
      * Length (when): 16.000000
      * MRR (oth): 0.620147
      * Length (other): 171.000000
   * wiki qa mixed set wh sub-based on tan 2015 (dev result): 
      * Top-1 Precision: 0.459677
      * Length: 124.000000
      * MRR: 0.628226
      * MRR (who): 0.733135
      * Length (who): 30.000000
      * MRR (when): 0.568182
      * Length (when): 11.000000
      * MRR (oth): 0.598264
      * Length (other): 83.000000
   * wiki qa mixed set wh sub-based on tan 2015 (test result): 
      * Top-1 Precision: 0.486275
      * Length: 255.000000
      * MRR: 0.657507
      * MRR (who): 0.658725
      * Length (who): 68.000000
      * MRR (when): 0.753819
      * Length (when): 16.000000
      * MRR (oth): 0.648011
      * Length (other): 171.000000
   * wiki qa fullset on rao 2016 (dev result): 
      * map score: 0.68406
      * mrr score: 0.68983
   * wiki qa fullset on rao 2016 (test result): 
      * who map score: 0.7893
      * who mrr score: 0.7836
      * where map score: 0.8009
      * where mrr score: 0.8197
      * when map score: 0.6258
      * when mrr score: 0.6225
      * map score: 0.6613
      * mrr score: 0.6739
   * wiki qa mixed set wh sub-based  on rao 2016 (dev result): 
      * map score: 0.69473
      * mrr score: 0.70245
   * wiki qa mixed set wh sub-based  on rao 2016 (test result): 
      * who test map score: 0.7507
      * mrr score: 0.7451
      * where test map score: 0.7462
      * mrr score: 0.7629
      * when test map score: 0.6225
      * mrr score: 0.6200
      * test map score: 0.6745
      * mrr score: 0.6852
    * trec qa full set on rao 2016 (dev result): 
       * map score: 0.76989
       * mrr score: 0.83661
       * who test map score: 0.6309
       * mrr score: 0.7500
       * where test map score: 0.8798
       * mrr score: 0.8939
       * when test map score: 0.7444
       * mrr score: 0.8684
       * test map score: 0.7041
       * mrr score: 0.8123
    * trec qa mixedset on rao 2016 (test result): 
       * dev map score: 0.82804
       * mrr score: 0.89201
       * who test map score: 0.7160
       * mrr score: 0.7448
       * where test map score: 0.8644
       * mrr score: 0.8818
       * when test map score: 0.7131
       * mrr score: 0.7588
       * test map score: 0.7916
       * mrr score: 0.8438





   * trec qa full set on tan 2015 (dev result): 
      * Top-1 Precision: 0.730769
      * MRR: 0.820838
      * Length: 78.000000
      * MRR (who): 0.863636
      * Length (who): 11.000000
      * MRR (where): 0.925926
      * Length (where): 9.000000
      * MRR (when): 0.810256
      * Length (when): 13.000000
      * MRR (oth): 0.792416
      * Length (other): 45.000000

   * trec qa full set on tan 2015 (test result): 
      * Top-1 Precision: 0.707865
      * MRR: 0.808268
      * Length: 89.000000
      * MRR (who): 0.563447
      * Length (who): 8.000000
      * MRR (where): 0.881818
      * Length (where): 11.000000
      * MRR (when): 0.727339
      * Length (when): 19.000000
      * MRR (oth): 0.860957
      * Length (other): 51.000000


  * trec qa mixed set wh sub-based on tan 2015 (dev result): 
      * Top-1 Precision: 0.756410
      * Length: 78.000000
      * MRR: 0.846810
      * MRR (who): 0.795455
      * Length (who): 11.000000
      * MRR (where): 1.000000
      * Length (where): 9.000000
      * MRR (when): 0.871795
      * Length (when): 13.000000
      * MRR (oth): 0.821508
      * Length (other): 45.000000
   * trec qa mixed set wh sub-based on tan 2015 (test result): 
      * Top-1 Precision: 0.764045
      * Length: 89.000000
      * MRR: 0.838987
      * MRR (who): 0.739583
      * Length (who): 8.000000
      * MRR (where): 0.927273
      * Length (where): 11.000000
      * MRR (when): 0.858396
      * Length (when): 19.000000
      * MRR (oth): 0.828308
      * Length (other): 51.000000










* 2017-1-31 / namgi
  * Job Done
    * pairwise/wikiQA/original/glove embeddings
      * who : test map score: 0.7138, mrr score: 0.7084
      * when : test map score: 0.6183, mrr score: 0.6157
      * where : test map score: 0.6027, mrr score: 0.6126
    * pairwise/wikiQA/method 2/wikiQA embeddings
      * who -> jason : test map score: 0.7486, mrr score: 0.7431
      * when -> 1994 : test map score: 0.5765, mrr score: 0.5738
      * where -> gettysburg : test map score: 0.6269, mrr score: 0.6216
    * pairwise/wikiQA/method 2/glove embeddings
      * who -> william : test map score: 0.7074, mrr score: 0.7017
      * when -> 1923 : test map score: 0.6679, mrr score: 0.6641
      * where -> florida : test map score: 0.6083, mrr score: 0.6156
    * pairwise/wikiQA/method 1/glove embeddings
      * who -> david : test map score: 0.7069, mrr score: 0.7013
      * when -> 1975 : test map score: 0.5930, mrr score: 0.5893
      * where -> jamaica : test map score: 0.5928, mrr score: 0.6001
    * pairwise/trecQA/original
      * who : test map score: 0.7071, mrr score: 0.7750
      * when : test map score: 0.8050, mrr score: 0.8947
      * where : test map score: 0.8692, mrr score: 0.8939
    * pairwise/trecQA/method 2/glove embeddings
      * who -> stenn : test map score: 0.7086, mrr score: 0.7812
      * when -> 1947-1956 : test map score: 0.8382, mrr score: 0.9211
      * where -> fussen : test map score: 0.8659, mrr score: 0.8636
    * search ner term for 'who', 'when', 'where' with SQuAD, methodology 2, glove embeddings
    * make [experiResult.csv](https://github.com/mynlp/qa/blob/master/data/result/experiResult.csv) with my works
  * To do 
    * run pairwise with SQuAD
    * revise pairwise to print top-1 pre/mrr of who/where/when data in all combined data
    * update experiResuTop-1 



* 2017-1-31 / tam
  * Job Done
        * wiki qa when only on tan 2015 (dev result): 
            *  Top-1 Precision: 0.818182
            * Length: 11.000000
            * MRR: 0.886364
        * wiki qa when only on tan 2015 (test result): 
            * Top-1 Precision: 0.562500
            * Length: 16.000000
            * MRR: 0.680804
        * wiki qa when -> 1923 on tan 2015 (dev result): 
            * Top-1 Precision: 0.636364
            * MRR: 0.780303
        * wiki qa when -> 1923 on tan 2015 (test result): 
            * Top-1 Precision: 0.562500
            * MRR: 0.686932
        * wiki qa when -> 1975 on tan 2015 (dev result): 
            * Top-1 Precision: 0.818182
            * MRR: 0.859091

        * wiki qa when -> 1975 on tan 2015 (test result): 
           * Top-1 Precision: 0.562500
           * MRR: 0.673958
        * wiki qa who only on tan 2015 (dev result):
            * Top-1 Precision: 0.4
            * Length: 15.000000
            * MRR: 0.6433
        * wiki qa who only on tan 2015 (test result):
            * Top-1 Precision: 0.5
            * Length: 34.000000
            *  MRR: 0.6846
        * wiki qa who -> William on tan 2015 (dev result):
            * Top-1 Precision: 0.733333
            * MRR: 0.817778
        * wiki qa who -> william on tan 2015 (test result):
            * Top-1 Precision: 0.500000
            * MRR: 0.691993
        * wiki qa who -> david on tan 2015 (dev result):
            * Top-1 Precision: 0.733333
            * MRR: 0.810317
        * wiki qa who -> david on tan 2015 (test result):
            * Top-1 Precision: 0.676471
            * MRR: 0.783123
        * wiki qa where only on tan 2015 (dev result):
           * Top-1 Precision: 0.705882
           * Length: 17.000000
           * MRR: 0.818627
        * wiki qa where only on tan 2015 (test result):
           * Top-1 Precision: 0.500000
           * Length: 22.000000
           * MRR: 0.691919
       * wiki qa where -> florida on tan 2015 (dev result):
           * Top-1 Precision: 0.705882
           * MRR: 0.813725
       * wiki qa where -> florida on tan 2015 (test result):
           * Top-1 Precision: 0.681818
           * MRR: 0.768905
       * wiki qa where -> jamaica on tan 2015 (dev result):
           * Top-1 Precision: 0.647059
           * MRR: 0.779412
       * wiki qa where -> jamaica on tan 2015 (test result):
           * Top-1 Precision: 0.681818
           * MRR: 0.766123
       * all wiki qa on tan 2015 (dev result): 
           * Top-1 Precision: 0.460317
           * Length: 126.000000
           * MRR: 0.628810
           * MRR (who): 0.626667
           * Length (who): 15.000000
           * MRR (where): 0.676471
           * Length (where): 17.000000
           * MRR (when): 0.636364
           * Length (when): 11.000000
           * MRR (oth): 0.618434
           *Length (other): 83.000000
       * all wiki qa on tan 2015 (test result): 
           * Top-1 Precision: 0.465021
           * Length: 243.000000
           * MRR: 0.636479
           * MRR (who): 0.703654
           * Length (who): 34.000000
           * MRR (where): 0.475812
           * Length (where): 22.000000
           * MRR (when): 0.645312
           * Length (when): 16.000000
           * MRR (oth): 0.642967
           * Length (other): 171.000000
       * trec qa when only on tan 2015 (dev result): 
           * Top-1 Precision: 0.846154
           * MRR: 0.923077
           * Length: 13.000000
           * MRR (when): 0.923077
           * Length (when): 13.000000
       * trec qa when only on tan 2015 (test result): 
           * Top-1 Precision: 0.684211
           * MRR: 0.811404
           * Length: 19.000000
           * MRR (when): 0.811404
           * Length (when): 19.000000
       * trec qa when -> 1947-1956 on tan 2015 (dev result):
           * Top-1 Precision: 0.846154
           * MRR: 0.903846
       * trec qa when -> 1947-1956 on tan 2015 (test result):
           * Top-1 Precision: 0.684211
           * MRR: 0.828947
      * trec qa where only on tan 2015 (dev result): 
           * Top-1 Precision: 0.777778
           * MRR: 0.888889
           * Length: 9.000000
      * trec qa where only on tan 2015 (test result): 
           * Top-1 Precision: 0.818182
           * MRR: 0.893939
           * Length: 11.000000
      * trec qa where -> fussen on tan 2015 (dev result): 
           * Top-1 Precision: 0.888889
           *  MRR: 0.911111
           * Length: 9.000000
      * trec qa where -> fussen on tan 2015 (test result): 
           * Top-1 Precision: 0.909091
           * MRR: 0.922078
           * Length: 11.000000





    

    * trec qa who only on tan 2015 (dev result): 
       * Top-1 Precision: 0.9091
       * MRR: 0.9318
       * Length: 11
    * trec qa who only on tan 2015 (test result): 
       * Top-1 Precision: 0.5
       *  MRR: 0.6292
       *  Length: 8
    *  trec qa who -> stenn on tan 2015 (dev result):
        * Top-1 Precision: 0.9091
        * MRR: 0.9205
    *  trec qa who -> stenn on tan 2015 (test result):
        *  Top-1 Precision: 0.625
        * MRR: 0.7343       
    * all trec qa on tan 2015 (dev result): 
        * MRR: 0.808776
        * Length: 78.000000
        * MRR (who): 0.831169
        * Length (who): 11.000000
        * MRR (where): 0.861111
        * Length (where): 9.000000
        * MRR (when): 0.948718
        * Length (when): 13.000000
        * MRR (oth): 0.752407
        * Length (other): 45.000000
     * all trec qa on tan 2015 (test result): 
        * Top-1 Precision: 0.752809
        * MRR: 0.848348
        * Length: 89.000000
        * MRR (who): 0.736607
        * Length (who): 8.000000
        * MRR (where): 0.909091
        * Length (where): 11.000000
        * MRR (when): 0.843860
        * Length (when): 19.000000
        * MRR (oth): 0.854447
        * Length (other): 51.000000


  * 2017-1-18 / namgi
  * Job Done
    * treat unicode encoding problem
      * re-make wikiQA/SQuAD data
    * search ner term for 'who', 'when', 'where' with SQuAD, methodology 1
      * it uses dependency embeddings, 300 dim
      * 'what' is stopped, because other task which has more priority
    * generate the ner for what question for both methods on WikiQA data
  * To do 
    * run https://github.com/Jeffyrao/pairwise-neural-network and see result

* 2017-1-17 / tam
  * Module Working on:
    * Answer Classification
       * Job done:
          * Train by replacing "when" by "1147", found to be most similar to all answers to when questions in the wikiqa training data, untrainable embedding (264):
            * Top-1 Precision: 0.636364
            * MRR: 0.757576
          * Train by replacing "when" by "1147", found to be most similar to all answers to when questions in the wikiqa training data, trainable embedding:
            * Top-1 Precision: 0.636364
            * MRR: 0.744949
          * Train by replacing "where" by "schaumburg", found to be most similar to all answers to where questions in the wikiqa training data, untrainable embedding (224):
            * Top-1 Precision: 0.411765
            * MRR: 0.643791
          * Train by replacing "where" by "schaumburg", found to be most similar to all answers to where questions in the wikiqa training data, trainable embedding:
            * Top-1 Precision: 0.470588
            * MRR: 0.614216
          * Train by replacing "who" by "sumner", found to be most similar to all answers to who questions in the wikiqa training data, untrainable embedding (285):
            * Top-1 Precision: 0.600000
            * MRR: 0.756667
          * Train by replacing "who" by "sumner", found to be most similar to all answers to who questions in the wikiqa training data, trainable embedding:
            * Top-1 Precision: 0.666667
            * MRR: 0.796296
         * Train by replacing "what" by "micorstate", found to make the question most similar to the answer after replacing what in the wikiqa training data , untrainable embedding:
           * Top-1 Precision: 0.388889
           *  MRR: 0.567797
        * Train by replacing "what" by "micorstate", found to make the question most similar to the answer after    replacing what in the wikiqa training data , trainable embedding:
Top-1 Precision: 0.375000
MRR: 0.551686

* Train by replacing "what" by "thioredoxin", found to make the question most similar to the answer after replacing what in the wikiqa training data , untrainable embedding:
* Top-1 Precision: 0.416667
* MRR: 0.597405

 * Train by replacing "what" by "thioredoxin", found to make the question most similar to the answer after    replacing what in the wikiqa training data , trainable embedding:
            * Top-1 Precision: 0.458333
            * MRR: 0.626596

 * all questions, no replacement, untrainable embedding: (2733) 
             * Top-1 Precision: 0.492063
* MRR: 0.644679
 * all questions, no replacement, trainable embedding: (2733) 
           *  Top-1 Precision: 0.500000
* MRR: 0.647911

 * other questions, no replacement, trainable embedding: (670) 
              * Top-1 Precision: 0.272727
              * MRR: 0.413537
 * other questions, no replacement, trainable embedding: (670) 
              * Top-1 Precision: 0.272727
              * MRR: 0.411328

          
       





* 2017-1-12 / namgi
  * Job Done
    * search replace term for 'who', 'when', 'where', 'what' with SQuAD
      * tuba, graphite, 75th, punic
      * it uses normal embeddings by only SQuAD data
      * with dependency embeddings, it takes time much, so it is stopped now
      * it is methodology 2
    * search ner term for 'who', 'when', 'where', 'what' with WikiQA, methodology 1
      * it uses dependency embeddings, 300 dim
  * To do 
    * check parsing/pre-processing option for data-set
    * do optional task with WikiQA

* 2017-1-12 / tam
  * Module Working on:
    * Answer Classification
        * Job done:
                     
           * Train by replacing "who" by "tuba", found to be closest to all answers in the squad training data , untrainable embedding:
                 * Top-1 Precision: 0.532015
                 *   MRR: 0.665529
 
           * Train by replacing "who" by "tuba", found to be closest to all answers in t * Top-1 Precision: 0.666667
            * MRR: 0.796296he squad training data , trainable embedding:
                 * Top-1 Precision: 0.634652
                 *  MRR: 0.740331

          *  To do:
              * where questions and answers are not training properly, probably due to missing embedding.

* 2016-12-27 / namgi
  * Job Done
    * making new SQuAD data set
      * remake answer data to make it shorter as same as wikiQA
    * Search replace term for 'when', 'where' with WikiQA
      * 1994, gettysburg
  * To do 
    * do same task with SQuAD data    
    * make 'what' class term list

* 2016-12-27 / tam
  * Module Working on:
    * Answer Classification
        * Job done:
             
            * Train by replacing "who" by "jason", found to make the question most similar to the answer after replacing who in the wikiqa training data , trainable embedding:
                * Top-1 Precision: 0.800000 
                * MRR: 0.883333 
            * Train by replacing "who" by "jason", found to make the question most similar to the answer after replacing who in the wikiqa training data , untrainable embedding:
                * Top-1 Precision: 0.866667
                * MRR: 0.911111 


            * Train by replacing "where" by "gettysburg", found to make the question most similar to the answer after replacing where in the wikiqa training data , trainable embedding:
                * Top-1 Precision: 0.470588
                * MRR: 0.673529
           * Train by replacing "where" by "gettysburg", found to make the question most similar to the answer after replacing where in the wikiqa training data , untrainable embedding:
                * Top-1 Precision: 0.647059
                *  MRR: 0.746148
           * Train by replacing "when" by "1994", found to make the question most similar to the answer after replacing when in the wikiqa training data, untrainable embedding:
                 * Top-1 Precision: 0.454545
                 * MRR: 0.627273    
           * Train by replacing "when" by "1994", found to make the question most similar to the answer after replacing when in the wikiqa training data, trainable embedding:
                 * Top-1 Precision: 0.636364
                 * MRR: 0.765152
            * who questions, no replacement, trainable embedding:
                * Top-1 Precision: 0.733333
                * MRR: 0.801795
            * who questions, no replacement, untrainable embedding:
                * Top-1 Precision: 0.800000
                * MRR: 0.875000
            * when questions, no replacement, trainable embedding:
                * Top-1 Precision: 0.545455
                * MRR: 0.659091    
            * when questions, no replacement, untrainable embedding:
                * Top-1 Precision: 0.636364    
                * MRR: 0.765152    
            * where questions, no replacement, trainable embedding:
     　　　　  
                * Top-1 Precision: 0.352941        
                * MRR: 0.593697
            * where questions, no replacement, untrainable embedding:     　　　　
                * Top-1 Precision: 0.588235    
                * MRR: 0.719608    
            * what questions, no replacement, trainable embedding: (1290)     　　　　 
                 * Top-1 Precision: 0.458333
                 * MRR: 0.620283
              
            * what questions, no replacement, untrainable embedding: (1290) 
                 * Top-1 Precision: 0.388889
                 * MRR: 0.566612
      
* 2016-12-22 / tam 
  * Plan for ACL
     * Method to propose: Answer Type Classification
     * Experiment Setups:
        * Replace question word with random answer to other questions of a type (who, where, when...) 
        * Replace question word by ner with minimal cos distance to all answers of the relevant type in training data
        * No replacement of question word (control)
     * Major Relevant Experiment with help from Namgi:
        * Replace who with random answer to other who questions (normal embeddings) in wikiqa
        * Replace who by a misidentified ner "religious" which has minimal cos distance to all answers of who questions in training data  (normal embeddings) in wikiqa 
        * control exp using wikiqa 
        * Check whether all person type ner in wiki form a cluster in wiki dependency-based embeddings
     * Experiment to run:
         * Repeat all experiment with at least "where" and "when" (if possible, "what")
         * Repeat all experiment with stanford qa, insurance qa data (when trying doc classification with stanford qa, the accuracy is very high. So it may not boost performance any further. insuranceqa does not identify short answer. we can only reuse words for replacing question words in other data set (any good idea?))
         * Repeat all experiment on dependency embedding 
         * Repeat all experiment with full wiki embedding (instead of embedding generated from qa set only)
         * Check the proportion of name entities among answers in wikiqa or stanford qa
         * Check whether ner of a type (at least person, place) in wiki form a cluster in wiki dependency-based embeddings and normal embedding
         * Change setting of the current implementation to meet performance claimed in original paper for insuranceqa 
    

* 2016-12-22 / namgi
  * Module of Tam-san's project
    * Job Done:
      * Make a plot with dependency embedding
        * as same WikiQA embedding, ner term and candidate answers are scattered.
      * Search replace term for 'who'
        * jason, bacon will be used for experiment
    * To do:
      * Make SQuAD data set for our task : answer needs to be more less
      * Other works are decided after selecting our task for ACL
         

* 2016-12-15 / tam
  * Module Working on:
    * Answer Classification
        * Job done:
            * Create a dependency vector of the whole wiki
            * Train by keeping what, when, where, who questions in transformed data (random answers of other questions), trainable embedding:
                * Top-1 Prec: 0.556522 (value trainable normal embedding of the QA data: 0.5043)
                * MRR: 0.688734 (value for trainable normal embedding of the QA data: 0.6689)      
            * Train by keeping what, when, where, who questions in transformed data (random answers of other questions), untrainable embedding:
                * Top-1 Prec: 0.521739    
                * MRR: 0.681826  
            * Train by keeping what, when, where, who questions in untransformed data, untrainable embedding:
                * Top-1 Pre: 0.556522
                * MRR: 0.683993    
            * Train by keeping what, when, where, who questions in untransformed data, untrainable embedding:
                * Top-1 Prec: 0.504348
                * MRR: 0.637423


        * To do:
            * Regenerating training and evaluation data for control experiment (Now running)
            * Replacing questions with named entities with minimum cos distance to all answers in the training set in the dependency-based vector space and repeat regeneration, training and evaluation (What Namgi is doing with normal embeddings)
           

    * Question  Formulation
        * To do:
            * still waiting for question generation to finish on nii server

* 2016-12-15 / namgi
  * Module of Tam-san's project
    * Job Done:
      * Question reformulation with candidate answer
        * use Stanford NER library to collect candidate answer in WikiQA Corpus
        * search one NER term which has closest distance with all good answer, when 'who' is replaced with this ner term in all question
        * try to train `one NER term + question - 'who'` data and test
          * only 'who' question data, and batch 10 X epoch 100
          * Top-1 Precision: 0.529412 
          * MRR: 0.696870
        * baseline result
          * NOT replaced, orginal data, and batch 10 X epoch 100
          * Top-1 Precision:0.470588 
          * MRR: 0.650140
    * To do:
      * make whoQA with WikiQA, SQuADQA, and others.

* 2016-12-08 / namgi
  * Module of Tam-san's project
    * Job Done:
      * Performance Test with re-train SQuAD data
        * Top-1 Precision: 0.945601
        * MRR: 0.967829
        * Question sentence used proper noun might cause very high performance
      * Question reformulation with candidate answer
        * to make one vector value with multi-term : head, foot, average
        * all of those method, terms are scattered, not clustered
    * To do:
      * revise SQuAD training data for making dev-set
      * check cosine distance between original/replaced question with answers


* 2016-12-03 / tam
  * Module Working on:
    * Answer Classification
        * Job done:
            * Train by keeping only what, when, where, who questions in transformed data:
                * Top 1 Prec: 0.5043
                * MRR: 0.6689
           * Train by keeping only what, when, where, who questions in untransformed data:
                * Top 1 Prec: 0.5478
                * MRR: 0.6902
       * To do:
           * try with dependency vector
           * try with different sets of name entities 
           * try input created by applying various vector operations to the input and something else (like POS) 
    * Question  Formulation
        * To do:
            * waiting for question generation to finish on nii server
 

* 2016-12-01 / tam
  * Module Working on:
    * Query Formulation (It now becomes answer formulation)
        * To Do: 
            * Still waiting for program to finish on Nii normal server
  * Module Working on:
    * Answer Classification
        * Job done:
            * Keep only what, when, where, who questions in both transformed data (question words replaced by random 
answers) and control data (Result reported previously is based on mixing untransformed data (Why, how questioned with no answer noun phrase to be replaced) with transformed data. This is found to make ML less effective)
        * To do:
            * Waiting for program to finish on Amazon server    

* 2016-12-01 / namgi

  * My own research
    * Pipeline problem
      * There are several researches for Word Sense Induction
      * There are no research for adopting the result of WSI to new document : but only one
    * Li & Jurafsky (2015)
      * to the my best of knowledge, it is only one paper for WSI pipeline to other NLP task
      * but its conclusion is that : WSI is not effective for performance improvement of NLP.
        if you want to increase performance, just use more dimension of term vector.
      * I think it has some limitation :
        * they use CRP(Chinese Restaurant Process) algorithm for pipeline : then other algorithm?
        * their WSI is 69% accuracy for SCWS dataset : maybe it is too low?
        * they compare 300-dimension with 100-dimension + WSI : there are not 300-dim + WSI
    * There is implementation of this paper by author : https://github.com/jiweil/mutli-sense-embedding
      * it consist of both Java and Python, and lack of data

    * To do:
      * implement the model of Li & Jurafsky (2015) by myself
      * study for CRP algorithm, search alternative
 
  * Module of Tam-san's project
    * Job Done:
      * Re-train SQuAD data as 1 paragraph -> 1 answers
      * Check question term dictionary
        * there are several 'multi-terms answers' : can't be simply converted w2v embedding
        * simple 2-dimension graph with one term answers : all terms are scattered, not clustered
        * in my opinion, it may not have similarity between question terms

    * To do:
      * Treat multi-terms answers's word vector
      * Combine all data-set and codekansas code : make new repository for combined system

* 2016-11-24 / tam
  * Module Working on:
    * Query Formulation (It now becomes answer formulation)
  * Job Done:
    * Done with the 1st very buggy version of a complete system that calls the question generation codes based on the result of the rule-based question classification module 
  * To Do:
    * Remove several major bugs of the system
    * Train and Evaluate with the processed data

      
* 2016-11-24 / namgi 
  * Module of Tam-san's project
    * Job Done:
      * Train 200 batch x 10 epoch with Pre-process StanfordQA data-set(SQuAD)
        * Top-1 Precision: 0.741911 
        * MRR: 0.842635
      * Train 20 batch x 20 epoch with origin WikiQA data
        * Top-1 Precision: 0.436214 
        * MRR: 0.626701
      * Train 20 batch x 20 epoch with processed WikiQA data by Question Term Replacing
        * Top-1 Precision: 0.386831 
        * MRR: 0.593040
    * To do:
      * Search for better usage of Question Term
      * Combine all data-set and codekansas code : make new repository for combined system

* 2016-11-17 / namgi 
  * Papers Survey
    * Li, J., & Jurafsky, D. (2015). Do multi-sense embeddings improve natural language understanding?. arXiv preprint arXiv:1506.01070.

  * Module of Tam-san's project
    * Job Done:
      * Download/Study StanfordQA data-set
      * Make 'question_term : real_terms' dictionary(below qTerm) with WikiQA
    * Now Working:
      * Adjust qTerm data to train WikiQA data
      * Check the effect of qTerm to performance
    * To do:
      * Evaluate performance with baseline (original WikiQA)
      * Check whether qTerm methodology works well or not
      * if need, make new qTerm entity recognition system.

* 2016-11-10 / Tam
  * Module Working on:
    * Query Formulation (It now becomes answer formulation)
  * Job Done:
    * Done with the 1st version of  a simple rule-based question classification module (Subj Question/Obj Question classification by POS order) for the original questions
    * Get Namgi to make some [question generation code](http://www.cs.cmu.edu/~ark/mheilman/questions/) done for someone's PhD to work
  * To Do:
    * Improve the question classification module for the original questions
    * Use the question generation code by somebody to generate question from answers
    * Select from the multiple questions generated based on the result of question classification
    * Use the matched original questions and generated questions for training and testing

* 2016-11-10 / namgi 
  * Module of Tam-san's project
    * Job Done:
      * Pre-process TrecQA data : small, full set
      * Commit used code and data-set in gitLab
      * Train 20 batch x 100 epoch with small TrecQA data
        * Top-1 Precision: 0.641791 
        * MRR: 0.738134
      * Train 10 batch x 100 epoch with full TrecQA data
        * Top-1 Precision: 0.707865 
        * MRR: 0.806902
      * This run is just fo
      * This run is just for test : not optimized parameter
    * To do:
      * Optimize parameter in codecnasas's model
      * search novel method for query reformulation with entity recognition

* 2016-11-02 / namgi 
  * Survey paper
    * Di Wang, & Nyberg, E. (2015). A Long Short-Term Memory Model for Answer Sentence Selection in Question Answering. Acl.
    * Hermann, K. M., Grefenstette, E., Espeholt, L., Kay, W., Suleyman, M., & Blunsom, P. (2015, June 10). Teaching Machines to Read and Comprehend. arXiv.org.

  * Module of Tam-san's project
    * Job Done:
      * Set up automatic-qusetion-generation library
      * Split pre-processing code with raw-data set in gitLab

    * Now Working:
      * Make a code to pre-process TrecQA data

    * To do:
      * Check QA model's performance with TrecQA data
      * search novel method for query reformulation with entity recognition


* 2016-10-28 / Tam
  * Findings:
      * The serious drop in performance when testing with small amount of insuraceQA data means that we cannot test manually fixed question. 
  * To Do:
      * Two choices:
        * Try the test on TrecQA
        * Trust the result of testing manually fixed question on WikiQA and proceed with developing a probablistic grammar based on annotation (crowd sourcing possible?)
     * Now looking for existing tools for preordering in translation that can be adapted to developing such a probablistic grammar

* 2016-10-26 / namgi 
  * Survey for my own research
    * Danushka Bollegala, Alsuhaibani Mohammed, Takanori Maehara and Ken-Ichi Kawarabayashi (2016): "Joint word representation learning using a corpus and a semantic lexicon", in Proceedings of the 30th AAAI Conference on Artificial Intelligence (AAAI'16), Phoenix, Arizona, Unitate States, February 12--17, 2016, to appear.

  * Module of Tam-san's project
    * Job Done:
      * import codekansas's work to update LSTM, Attention model
      * generate new word embedding file for testing
      * set up gitlab's projects
      * Train 20 batch x 100 epoch with 200 sample in train set, unfixed question
        * Top-1 Precision: 0.050847
        * MRR: 0.145787
      * Train 20 batch x 100 epoch with 200 sample in test set, unfixed question
        * Top-1 Precision: 0.016667
        * MRR: 0.044367
      * it seems like the problem of sample's size: 200 is too small
    * To do:
      * Split the repository containing all the preprocessing programs (insurace_qa_python) to 3 repositories, each containing only programs for handling one set of data (insuranceQA V1/insuranceQA V2/WikiQA ) ---edited by Tam
      * Create a new repository containing a new set of preprocessing programs for the TrecQA data --edited by Tam (to be discussed with Miyao)
      * Trying to change entities to `Entity`  in insuranceQA data (?) ---edited by Tam
        * adoption of [Teaching Machines to Read and Comprehend](https://arxiv.org/abs/1506.03340), just one of candidates --- commented by namgi


* 2016-10-20 / namgi
  * Survey for my own research
    * Tian, F., Dai, H., Bian, J., Gao, B., Zhang, R., & Chen, E. (2014). A Probabilistic Model for Learning Multi-Prototype Word Embeddings. The 25th International Conference on Computational Linguistics.
    * Vu, T., & Parker, D. S. (2016). K-Embeddings: Learning Conceptual Embeddings for Words using Context. Presented at the Proceedings of NAACL-HLT.
    * Camacho-Collados, J., Pilehvar, M. T., & Navigli, R. (2016). Nasari: Integrating explicit knowledge and corpus statistics for a multilingual representation of concepts and entities. Artificial Intelligence, 240, 36–64. http://doi.org/10.1016/j.artint.2016.07.005

  * Module of Tam-san's project
    * Job Done:
      * set up GPU server to run his code
      * key error report such as shareTestV2.py
      * check that code run completely
    * To do:
      * Following to indication of Tam-san, do something for code running
      * survey Query Formulation method for improving performance


* 2016-10-18
    * Modules working on: InsuraceQA data/Query Formulation
    * Job Done:
        * use pickled dictionary or list for input to training   
        * Train 100 epoch with 200 questions fixed by hand   
            * Top-1 Precision: 0.000000   
            * MRR: 0.049952   
       * Train 100 epoch with the same number of unfixed questions   
            * Top-1 Precision: 0.016949    
            * MRR: 0.071378    

    * To Do:
        * look for reasons for weird result



* 2016-10-6
    * Modules working on: InsuraceQA data/Query Formulation
    * Job Done:
       * found the cause of strange precision/mrr when testing data fixed by hand: integers are used as keys for questions and lexical items but json does not allow integers as keys of dictionaries
       * tried not saving a dictionary in json format but storing list of dictionaries as a json file but it causes unresolvable problems when reading each item of the list
       * give up using json formatted data and go back to using pickled dictionaries and list instead
       * regenerated the pickled data
   * To do:
       * change the training program to incorporated data fixed by hand and put in json format (format conversion)  
       


* 2016-10-6    
    * Modules working on: InsuraceQA data/Query Formulation
    * Job Done:
        * train with 200 questions fixed by hand    
        * Train 1000 epoch with first 200 questions fixed by hand    
            * Top-1 Precision: 0.016949    
            * MRR: 0.065476  
        * train with the original 200 questions     
        * Train 1000 epoch with first 200 questions
            * Top-1 Precision: 0.016949    
            * MRR: 0.070165
   * To Do:
       * Apparently some bugs are producing the strange Precision/MRR values
       * Trace the bug causing the strange Prec/MRR values (probably confusing integers with strings when looking for keys of questions/answers)



* 2015-09-26    
    * Modules working on: WikiQA data/Query Formulation
    * Job Done:
        * train with only where questions fixed by hand    
        * Train 100 epoch with where questions fixed by hand    
            * Top-1 Precision: 0.529412    
            * MRR: 0.656818  
        * train with only where questions     
        * Train 100 epoch with where questions   
            * Top-1 Precision: 0.470588    
            * MRR: 0.644029







* 2015-09-22    
    * Modules working on: WikiQA data/Query Formulation
    * Job Done:
        * fix all where questions by hand    
        * Train 1000 epoch with where questions fixed by hand    
            * Top-1 Precision: 0.407407    
            * MRR: 0.584425  
    * To do:
        * Check for bugs when incorporating fixed questions 
        * Try the same on insurance data   


* 2016-09-15
     * Modules working on: WikiQA data/Query Formulation
     * Job Done:
         * Train 1000 epoch with question words replaced by zeros:    
             * Top-1 Precision: 0.288066    
             * MRR: 0.484206
        * Train 1000 epoch with changed word order:    
             * Top-1 Precision: 0.412955    
             * MRR: 0.586496     
        * Train 1000 epoch with changed word order for where only:    
             * Top-1 Precision: 0.432099   
             * MRR: 0.592036
         * Train 1000 epoch with changed word order for when only:    
             * Top-1 Precision: 0.372470   
             * MRR: 0.558415
         * Train 1000 epoch with changed word order for what only:    
             * Top-1 Precision: 0.316872   
             * MRR: 0.504918
         * Train 1000 epoch with no change in word order but excluding question with less than 3 words:    
             * Top-1 Precision: 0.395062   
             * MRR: 0.578043
         * Manually check 100 of [the result of simple reformulation on where questions ](https://kmcs.nii.ac.jp/apps/gitlab/wailoktam/insurace_qa_python/blob/master/debugWhere)
              * 52/100 of questions are not grammatical (excluding mismatch between "human names" and "located at")
       * To do:
         * Complex reformulation rules based on parsing result

          
         




* 2016-09-08
     * Modules working on: WikiQA data/Query Formulation
        
    * Job Done
        * Train 100 epochs with simple query formulation (question words replaced by zero + change word order to declarative):
             * Top-1 Precision: 0.376518
             * MRR: 0.550335
        * Train 100 epochs without formulation:
            * Top-1 Precision: 0.370370    
            * MRR: 0.559743 

        * Train 1000 epochs with formulation (question words replaced by zero + change word order to declarative): 
           * Top-1 Precision: 0.358025
           * MRR: 0.544598
        * Train 1000 epochs  without formulation:    
            * Top-1 Precision: 0.436214    
            * MRR: 0.594481 
      * To do:   
        * Train with change word order to declarative + no replacement of question words       
        * Train with replacement of question words by zero +  no change in word order    
        * Find bugs in training    
        * Trying query formulation with insurance data    
      * [Baseline performance here](https://github.com/mynlp/qa/wiki/Baseline-Performance) 



    
 


* 2016-08-27    
    * Modules working on: WikiQA data/Query Formulation
        
    * Job Done
        * Finish processing WikiQA data in json format  
        * First version of query formulation based on http://trec.nist.gov/pubs/trec11/papers/usc.hermjakob.pdf
    * To do    
        * Debugging (Now query formulation rules mess up the data)

* 2016-08-21    
    * Modules working on: WikiQA data 
    * Job Done     
        * Put in json format for sharing    
        * Extract vocabulary (separate vocabulary for base and inflected forms)
        * Convert tokens to indices in vocabulary for use in training program    
    * To do   
        * Debugging (Now only questions and answers are generated correctly. Training/Test/Dev sets are empty)
        * Add short answers     



* 2016-08-07    
    * Modules working on: another baseline system based on attention mechanism [dos Santos et al. 2016](http://arxiv.org/abs/1602.03609) 
    * Job Done    
        * Rerun with some changes in objective function after some bugs are fixed in [somebody else's implementation] (https://github.com/codekansas/keras-language-modeling) by the original author
        * Report no difference in performance
        * find [another implementation in Theano](https://github.com/white127/insuranceQA-cnn-lstm) which claims to produce result similar to the author of the paper.
   * Modules working on: baseline system for [reading comprehension](http://uclmr.github.io/ai4exams/_papers/1506.03340.pdf)
    * Job Done
        * Find the [source] (https://github.com/thomasmesnard/DeepMind-Teaching-Machines-to-Read-and-Comprehend)
        * As the source is implemented in a package called "blocks", going thru [document of blocks](http://blocks.readthedocs.io/en/latest/) and getting [examples](https://github.com/mila-udem/blocks-examples) to work.




* 2016-06-23
    * Modules working on: another baseline system based on attention mechanism [dos Santos et al. 2016](http://arxiv.org/abs/1602.03609) 
    * Job Done    　　　　
        * Clone [somebody else's implementation] (https://github.com/codekansas/keras-language-modeling)　　　　  
        * Get it working [here](https://github.com/wailoktam/keras-language-modeling)    　　　　
        * Result after 100 epoch:        
             * Top-1 Precision: [0.428]    
             * MRR: [0.5760980037392689]    
        * Data Analysis: Found dominating majority of Yes/No questions    
        * Split data by question words(what/who/what/where/why/how/others) of questions and Evaluate:    
             * otherTest1    
                  * Top-1 Precision: 0.436693    
                  * MRR: 0.583844    
             * whyTest1    
                  * Top-1 Precision: 0.390244    
                  * MRR: 0.553643    
             * whereTest1    
                  * Top-1 Precision: 0.394737    
                  * MRR: 0.554224    
             * whoTest1    
                  * Top-1 Precision: 0.500000    
                  * MRR: 0.619944    
             * howTest1    
                  * Top-1 Precision: 0.366197    
                  * MRR: 0.535426    
             * whenTest1    
                  * Top-1 Precision: 0.375000    
                  * MRR: 0.569967    
             * whatTest1    
                  * Top-1 Precision: 0.390123    
    * To Do    
         * Check the content of otherTest1 in details (Not all non-5w1h questions go to others)       
         * Run on Japanese wiki data    

* 2016-06-03    
    * Modules working on: the whole network of a separate baseline system based on  [Minwei Feng, Bing Xiang, Michael R. Glass, Lidan Wang, Bowen Zhou. 2015](http://arxiv.org/abs/1508.01585) for comparison
    * Job Done
        * Finish Arch 1.0 (separate weight for Q & A, FC->CONV)
        * Some parameters are set at a different  value due to implementation and execution issues
            * margin 0.09 -> 0 
            * filter# 1000 -> 10
        * Fed w 100 (token number per sentences) x 100 (word vector length)
        * Evaluation result: 
             * 0.5 Accuracy (chosen for quick implementation) compared w 41.7/39.5 Top 1 Precision in Feng et al (2015)
        * Possible cause of poor performance:
            * filling in too many all-zero vectors 
            * wrong interpretation of the mysterious FC layer w a dimension that does not match the input
            * different parameters
            * partly due to the poor performance of the original arch (the simplest but the worst in Feng et al
            * poorly trained word vector by word2vec
    * To Do
        * Try my implementation of Arch 1.0 on the InsuranceQA data used in Feng et al(2015)
        * Try different input matrix shape (reduce all zero vectors)
        * Use Glove for creating word vectors
        * Move to Arch 2.0 (Shared Weights, Best Performance)in Feng et al(2015)
        * Replace the mysterious FC layer with an RNN 

* 2016-04-23
    * Modules working on: the whole network of a separate baseline system based on  [Minwei Feng, Bing Xiang, Michael R. Glass, Lidan Wang, Bowen Zhou. 2015](http://arxiv.org/abs/1508.01585) for comparison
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
 