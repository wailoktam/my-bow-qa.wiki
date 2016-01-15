# Setup
Boost for Topic:2  
Boost for Head Verb:2  
Parse of Orig Query by Query Parser + Boolean Query (Boolean Operators: All Should)
 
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
Parse of Orig Query by Query Parser + Boolean Query (Boolean Operators: Question Should/Topic Must/Head verb Must)

# Result
ZeroDivisionError

# Setup
Boost for Topic:2  
Boost for Head Verb:2  
Parse of Orig Query by Query Parser + Boolean Query (Boolean Operators: Question Should/Topic Must/Head verb Should)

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

# Setup
Boost for Topic:10  
Boost for Head Verb:10   
Orig Query w Inline Boost Parsed by Query Parser

questions: 800  
precision: 0.013000  
recall: 0.110244  
found in titles: 97.000000  
found in docs: 716.000000  
total_answers: 1209.000000  
average answers per question: 1.511250  
non-zero type questions: 716  
non-zero type precision: 0.013547  
non-zero type recall: 0.117691  
answerable count: 726.000000  
answer same as title: 170.000000  

# Setup
Boost for Topic:10  
Boost for Head Verb:1   
Orig Query w Inline Boost Parsed by Query Parser

questions: 800  
precision: 0.012875  
recall: 0.109619  
found in titles: 96.000000  
found in docs: 722.000000  
total_answers: 1209.000000  
average answers per question: 1.511250  
non-zero type questions: 716  
non-zero type precision: 0.013547  
non-zero type recall: 0.118389  
answerable count: 726.000000  
answer same as title: 170.000000  

# Setup
Boost for Topic:1  
Boost for Head Verb:1 
Orig Query w Inline Boost Parsed by Query Parser


questions: 800  
precision: 0.012125  
recall: 0.102744  
found in titles: 90.000000  
found in docs: 702.000000  
total_answers: 1209.000000  
average answers per question: 1.511250  
non-zero type questions: 716  
non-zero type precision: 0.012709  
non-zero type recall: 0.110708  
answerable count: 726.000000  
answer same as title: 170.000000  

# Setup
Boost for Topic:2  
Boost for Head Verb:1   
Orig Query w Inline Boost Parsed by Query Parser

questions: 800
precision: 0.012625  
recall: 0.107119  
found in titles: 94.000000  
found in docs: 726.000000  
total_answers: 1209.000000  
average answers per question: 1.511250  
non-zero type questions: 716  
non-zero type precision: 0.013268  
non-zero type recall: 0.115596  
answerable count: 726.000000  
answer same as title: 170.000000  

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
<question id="NIILC-ECQA2015-00481-01">
  <text>新幹線のモーターは、直流モーター、交流モーター？</text>
  <answers>
    <answer>交流モーター</answer>
  </answers>
  <meta>
    <A.3></A.3>
    <A.memo></A.memo>
    <B1>その他</B1>
    <B2>A</B2>
    <B3>科学</B3>
    <B4>モーター</B4>
    <B5>新幹線</B5>
    <B6>列車名</B6>
    <B7>モーター</B7>
    <B.memo></B.memo>
    <C.1>Select ?x Where { 新幹線 モーター ?x. }</C.1>
    <C.2>-</C.2>
    <C.memo></C.memo>
    <D.2></D.2>
    <D.3>唯一</D.3>
    <D.4>普通名詞</D.4>
    <D.memo></D.memo>
    <E.1>Y</E.1>
    <E.2>A</E.2>
    <E.3>新幹線</E.3>
    <E.4>概要</E.4>
    <E.5>従来の鉄道にはなかった時速200キロメートル超（現在では東北新幹線のE5系・E6系車両で最高時速320キロメートル）での高速運転を行うため、新たに線形の良い（急カーブや急坂が少なく緩やかな）専用の高速路線を建設する。軌間（レールの間隔）は在来線の狭軌（1,067mm）より幅の広い標準軌（1,435mm）で、架線の電圧も在来線の交流2万ボルトより高い交流2万5000ボルトとなっている。車両も専用のものが用いられ、流線形で車体も大きな新幹線車両によって運転される。</E.5>
    <E.6></E.6>
    <E.7></E.7>
    <E.8></E.8>
    <E.memo>モーターが交流か直流かの記述はないが、電気が交流とあるのでわかる。</E.memo>
    <F.1>N</F.1>
    <F.2></F.2>
    <F.memo></F.memo>
  </meta>
</question>
<question id="NIILC-ECQA2015-00911-01">
  <text>太陽系の第五惑星は何という星ですか？</text>
  <answers>
    <answer>木星</answer>
  </answers>
  <meta>
    <A.3></A.3>
    <A.memo></A.memo>
    <B1>なに＋ひらがな</B1>
    <B2>A</B2>
    <B3>科学</B3>
    <B4>星</B4>
    <B5>太陽系</B5>
    <B6>天体名_その他</B6>
    <B7>惑星</B7>
    <B.memo></B.memo>
    <C.1>Select ?x Where { 太陽系 第五惑星 ?x. }</C.1>
    <C.2>順序</C.2>
    <C.memo></C.memo>
    <D.2></D.2>
    <D.3>唯一</D.3>
    <D.4>惑星名</D.4>
    <D.memo></D.memo>
    <E.1>Y</E.1>
    <E.2>A</E.2>
    <E.3>太陽系</E.3>
    <E.4>主要天体</E.4>
    <E.5></E.5>
    <E.6></E.6>
    <E.7></E.7>
    <E.8></E.8>
    <E.memo>表で記載</E.memo>
    <F.1>N</F.1>
    <F.2></F.2>
    <F.memo></F.memo>
  </meta>
</question>

The questions are all put back as the program is now able to handle them
