## pre retrieval
`AvIDF,AvICF, SCQ, NSCQ`

- AvIDF  
iDFの平均に基づいてクエリの難易度を決定する  
<a href="https://www.codecogs.com/eqnedit.php?latex=AvIDF&space;=&space;\frac{1}{|q|}\sum_{\omega&space;\in&space;q}\{\log\frac{|D|}{df(q_w))}&space;\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?AvIDF&space;=&space;\frac{1}{|q|}\sum_{\omega&space;\in&space;q}\{\log\frac{|D|}{df(q_w))}&space;\}" title="AvIDF = \frac{1}{|q|}\sum_{\omega \in q}\{\log\frac{|D|}{df(q_w))} \}" /></a>

- AvICF  
iDFを使用するかわりにクエリのTFを使用  
<a href="https://www.codecogs.com/eqnedit.php?latex=AvITF&space;=&space;\frac{1}{|q|}\sum_{\omega&space;\in&space;q}\{\log\frac{|t|}{tf(q_w))}&space;\}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?AvITF&space;=&space;\frac{1}{|q|}\sum_{\omega&space;\in&space;q}\{\log\frac{|t|}{tf(q_w))}&space;\}" title="AvITF = \frac{1}{|q|}\sum_{\omega \in q}\{\log\frac{|t|}{tf(q_w))} \}" /></a>

- SCQ  
<a href="https://www.codecogs.com/eqnedit.php?latex=SCQ&space;=&space;\sum&space;_{t\in&space;Q}&space;(1&plus;\ln({f_{c,t}}))\times\ln(1&plus;\frac{N}{f_t}{})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?SCQ&space;=&space;\sum&space;_{t\in&space;Q}&space;(1&plus;\ln({f_{c,t}}))\times\ln(1&plus;\frac{N}{f_t}{})" title="SCQ = \sum _{t\in Q} (1+\ln({f_{c,t}}))\times\ln(1+\frac{N}{f_t}{})" /></a>

- NSCQ  
<a href="https://www.codecogs.com/eqnedit.php?latex=NSCQ&space;=&space;\frac{SCQ}{|Q|_{t\in&space;Q}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?NSCQ&space;=&space;\frac{SCQ}{|Q|_{t\in&space;Q}}" title="NSCQ = \frac{SCQ}{|Q|_{t\in Q}}" /></a>  


**AvIDFやAvITFはnDCGとの相関低い**  
**SCQ,NSCQはTF,IDFを利用していて、nDCGとの相関が高い.**  
**→tf,idfを用いて評価する = SCQで**

https://lucene.apache.org/core/4_0_0/core/org/apache/lucene/search/similarities/TFIDFSimilarity.html