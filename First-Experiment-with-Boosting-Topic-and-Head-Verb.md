# Setup
Boost for Topic:2  
Boost for Head Verb:2  
Boolean Operators: All Should  
 
# Result
questions: 800  
precision: 0.013875  
recall: 0.120244  
found in titles: 104.000000  
found in docs: 735.000000  
total_answers: 1209.000000  
average answers per question: 1.511250  
non-zero type questions: 716  
non-zero type precision: 0.014525  
non-zero type recall: 0.128864  
answerable count: 726.000000 

# Setup
Boost for Topic:2  
Boost for Head Verb:2  
Boolean Operators: Question Should/Topic Must/Head verb Must

# Result
ZeroDivisionError

# Setup
Boost for Topic:2  
Boost for Head Verb:2  
Boolean Operators: Question Should/Topic Must/Head verb Should

# Result
ZeroDivisionError

# Setup
Boost for Topic:10  
Boost for Head Verb:10  
Boolean Operators: All Should  
 
# Result
questions: 800  
precision: 0.013875  
recall: 0.120244  
found in titles: 104.000000  
found in docs: 735.000000  
total_answers: 1209.000000  
average answers per question: 1.511250  
non-zero type questions: 716  
non-zero type precision: 0.014525  
non-zero type recall: 0.128864  
answerable count: 726.000000 

# Log
Remove the following questions from input data because 
repetition of the topic word in two different forms(places) causes problems.

<question id="NIILC-ECQA2015-00167-01">
  <text>世界最大の海老は何エビ？</text>
  <answers>
    <answer>ロブスター</answer>
  </answers>
  <meta>
    <A.3></A.3>
    <A.memo></A.memo>
    <B1>なに＋カタカナ</B1>
    <B2>B</B2>
    <B3>科学</B3>
    <B4>-</B4>
    <B5>-</B5>
    <B6>-</B6>
    <B7>-</B7>
    <B.memo></B.memo>
    <C.1>Select ?x Where { 世界 最大エビ ?x. } </C.1>
    <C.2>順位</C.2>
    <C.memo></C.memo>
    <D.2>オマールエビ</D.2>
    <D.3>唯一</D.3>
    <D.4>軟体動物_節足動物名</D.4>
    <D.memo></D.memo>
    <E.1>Y</E.1>
    <E.2>B</E.2>
    <E.3>ロブスター</E.3>
    <E.4>冒頭</E.4>
    <E.5>ザリガニ下目、ひいてはエビ類としても最大級の大きさで、西洋料理では高級食材として扱われる。</E.5>
    <E.6></E.6>
    <E.7></E.7>
    <E.8></E.8>
    <E.memo></E.memo>
    <F.1>N</F.1>
    <F.2></F.2>
    <F.memo></F.memo>
  </meta>
</question>

<question id="NIILC-ECQA2015-00306-01">
  <text>明けの明星はなんという星か</text>
  <answers>
    <answer>金星</answer>
  </answers>
  <meta>
    <A.3></A.3>
    <A.memo></A.memo>
    <B1>なに＋ひらがな</B1>
    <B2>A</B2>
    <B3>科学</B3>
    <B4>星</B4>
    <B5>明けの明星</B5>
    <B6>惑星名</B6>
    <B7>別称</B7>
    <B.memo></B.memo>
    <C.1>Select ?x Where { ?x 別名 明けの明星. }</C.1>
    <C.2>-</C.2>
    <C.memo></C.memo>
    <D.2>水星</D.2>
    <D.3>複数</D.3>
    <D.4>惑星名</D.4>
    <D.memo></D.memo>
    <E.1>Y</E.1>
    <E.2>B</E.2>
    <E.3>金星</E.3>
    <E.4>冒頭</E.4>
    <E.5>地球から見ると、金星は明け方と夕方にのみ観測でき、太陽、月についで明るく見える星であることから、明け方に見えるのが「明けの明星」、夕方に見えるのが「宵の明星」という。</E.5>
    <E.6></E.6>
    <E.7>明けの明星</E.7>
    <E.8></E.8>
    <E.memo></E.memo>
    <F.1>Y</F.1>
    <F.2>Select ?x Where{ jwo-instance:明けの明星 jwo:nearly ?x. }</F.2>
    <F.memo></F.memo>
  </meta>
</question>

