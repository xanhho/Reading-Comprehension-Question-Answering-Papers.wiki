## QA over KG

#### List of Logical Forms:
* Lambda calculus
* Lambda DCS
* SPARQL

#### Notes:
* Hybrid: Use both structured and unstructured data
* ATM: Amazon Mechanical Turk
* Single: single-hop/simple question
* Multi: multi-hop/complex/compositional question
* Inter_Q: intermediary question
* Triple: A triple format. In Freebase, each element is an URL to Freebase. In Wikidata, each element is an id.

| Year | Dataset | #hops | Size | Source | Web/Paper | Query                                    | Data Infor                              | Note | Created by |
| ------------- | ------------- | ------------- | ------------- |------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
|2020| KQA Pro | multi | 120,000 | | [paper](https://arxiv.org/pdf/2007.03875.pdf)|  |  |  | | 
|2019| LC-QuAD 2.0 | multi | 30,000 | DBpedia + Wikidata|[paper](http://jens-lehmann.org/files/2019/iswc_lcquad2.pdf)| SPARQL  | Question + Query + template |  | crowdsourcing | 
|2019| FreebaseQA | single |  | | [paper](https://www.aclweb.org/anthology/N19-1028.pdf)|  |  |  | | 
|2018| ComplexWebQuestions | multi | 34,689 | WebQuestionsSP |[web](https://www.tau-nlp.org/compwebq), [paper](https://www.aclweb.org/anthology/N18-1059.pdf)| SPARQL | Question + Query + Ans | Hybrid | ATM
|2018| CSQA | multi | 1.6M | |[web](https://amritasaha1812.github.io/CSQA/), [paper](https://arxiv.org/pdf/1801.10314.pdf)|  |  |  | | 
|2017| MetaQA | multi | ~400,000 | WikiMovies |[paper](https://arxiv.org/pdf/1709.04071.pdf)|  |  |  | templates | 
|2017| LC-QuAD | multi | 5,000 | DBpedia |[paper](http://jens-lehmann.org/files/2017/iswc_lcquad.pdf)| SPARQL  | Question + Query + Inter_Q |  | crowdsourcing | 
|2017| SimpleQuestionsWikidata | single | 49,202 | Wikidata |[paper](http://ceur-ws.org/Vol-1963/paper555.pdf)|   | Question + Triple |  | manual | 
|2017| ComplexQuestions | multi | 150 | Freebase |[paper](http://papers.www2017.com.au.s3-website-ap-southeast-2.amazonaws.com/proceedings/p1191.pdf)|   |  | Use for testing | human annotators | 
|2016| WikiMovies | single |  | | [paper](https://www.aclweb.org/anthology/D16-1147.pdf)|  |  | Hybrid | | 
|2016| WEBQUESTIONSSP | single | 4,737 | Freebase |[paper](https://www.aclweb.org/anthology/P16-2033.pdf)| SPARQL  | Question + Query + URL |  | manual |
|2015| SimpleQuestions | single | 108,442 | Freebase |[paper](https://arxiv.org/pdf/1506.02075.pdf)|   | Question + Triple |  | human annotators |
|2015| QALD-5 | single | 468 | DBpedia |[paper](http://ceur-ws.org/Vol-1391/173-CR.pdf)| SPARQL   | Question + Query + Ans | Multilingual, Hybrid | manual |
|2013| WEBQUESTIONS | single | 5,810 | Freebase |[paper](https://www.aclweb.org/anthology/D13-1160.pdf)| list of descriptions  | Question + query + URL | query is text | ATM |
|2013| FREE917 | single | 917 | Freebase |[paper](https://www.aclweb.org/anthology/P13-1042.pdf)| Lambda calculus  | Question + Query | | 2 native speakers|