### Models - Multi-Passage Machine Reading Comprehension

####  Multi-passage datasets:
 * ComplexWebQuestions (CWebQ) - 2018 ([paper](https://www.aclweb.org/anthology/N18-1059.pdf))
 * QAngaroo - 2018 ([paper](https://transacl.org/ojs/index.php/tacl/article/viewFile/1325/299))
   * WikiHop
   * MedHop
 * HotpotQA - 2018 ([paper](https://arxiv.org/pdf/1809.09600.pdf))
 * RC-QED - 2019 ([paper](https://arxiv.org/pdf/1910.04601.pdf))
 * HybridQA - 2020 ([paper](https://arxiv.org/pdf/2004.07347.pdf))
 * 2WikiMultiHopQA - 2020 ([paper](https://www.aclweb.org/anthology/2020.coling-main.580.pdf))

#### List of models/papers
| Year | Title | Model| Datasets | Focus/Misc| Paper, Source Code |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 2019 (Nov 24) | Learning To Retrieve Reasoning Paths Over Wikipedia Graph For Question Answering |  | HotpotQA |  | [paper](https://arxiv.org/pdf/1911.10470.pdf) |
| 2019 (Nov 9) | Hierarchical Graph Network for Multi-hop Question Answering |  | HotpotQA |  | [paper](https://arxiv.org/pdf/1911.03631.pdf) |
| 2019 (Nov 4) | Select, Answer and Explain: Interpretable Multi-hop Reading Comprehension over Multiple Documents | SAE | HotpotQA  |  | [paper](https://arxiv.org/pdf/1911.00484v2.pdf) |
| 2019 (Oct 30) | Self-Assembling Modular Networks for Interpretable Multi-Hop Reasoning |  | HotpotQA |  | [paper](https://www.aclweb.org/anthology/D19-1455.pdf) |
| 2019 (Oct 15) | Answering Complex Open-domain Questions Through Iterative Query Generation | GOLDEN (Gold Entity) Retriever | HotpotQA |  | [paper](https://arxiv.org/pdf/1910.07000.pdf), [code](https://github.com/qipeng/golden-retriever) |
| 2019 (Oct 7) | Multi-hop Question Answering via Reasoning Chains |  | HotpotQA, WikiHop |  | [paper](https://arxiv.org/pdf/1910.02610.pdf)|
| 2019 (Sep 17) | Revealing the Importance of Semantic Retrieval for Machine Reading at Scale |  | HotpotQA, FEVER |  | [paper](https://arxiv.org/pdf/1909.08041.pdf), [code](https://github.com/easonnie/semanticRetrievalMRS) |
| 2019 (Jul 8) | Exploiting Explicit Paths for Multi-hop Reading Comprehension | PathNet | WikiHop |  | [paper](https://www.aclweb.org/anthology/P19-1263), [code](https://github.com/allenai/PathNet) |
| 2019 (Jul) | Token-level Dynamic Self-Attention Network for Multi-Passage Reading Comprehension | Dynamic Self-attention Network | SearchQA, Quasar-T, WikiHop |  | [paper](https://www.aclweb.org/anthology/P19-1218/) |
| 2019 (Jun 30) | Multi-hop Reading Comprehension through Question Decomposition and Rescoring | DECOMPRC | HotpotQA |  | [paper](https://www.aclweb.org/anthology/P19-1613), [code](https://github.com/shmsw25/DecompRC) |
| 2019 (Jun 15) | Multi-Hop Paragraph Retrieval for Open-Domain Question Answering | MUPPET | HotpotQA, SquAD |  | [paper](https://www.aclweb.org/anthology/P19-1222/), [code](https://github.com/yairf11/MUPPET) |
| 2019 (Jun 12) | Explore, Propose, and Assemble: An Interpretable Model for Multi-Hop Reading Comprehension | Explore-Propose-Assemble reader | WikiHop, MedHop |  | [paper](https://arxiv.org/pdf/1906.05210.pdf), [code](https://github.com/jiangycTarheel/EPAr) |
| 2019 (Jun 11) | Retrieve, Read, Rerank: Towards End-to-End Multi-Document Reading Comprehension | RE^3QA | TriviaQA, SQuAD |  | [paper](https://www.aclweb.org/anthology/P19-1221/), [code](https://github.com/huminghao16/RE3QA) |
| 2019 (Jun 6) | Dynamically Fused Graph Network for Multi-hop Reasoning | Dynamically Fused Graph Network (DFGN) | HotpotQA |  | [paper](https://www.aclweb.org/anthology/P19-1617.pdf), [code](https://github.com/woshiyyya/DFGN-pytorch) |
| 2019 (Jun 4) | Multi-hop reading comprehension across multiple documents by reasoning over heterogeneous graphs | Heterogeneous Document Entity graph | Qangaroo Wikihop |  | [paper](https://www.aclweb.org/anthology/P19-1260) |
| 2019 (Jun 4)| Cognitive Graph for Multi-Hop Reading Comprehension at Scale | CogQA (BERT + graph neural network) | HotpotQA |  | [paper](https://www.aclweb.org/anthology/P19-1259/), [code](https://github.com/THUDM/CogQA)|
| 2019 (May 29) | Answering while Summarizing: Multi-task Learning for Multi-hop QA with Evidence Extraction | Query Focused Extractor | HotpotQA, FEVER |  | [paper](https://www.aclweb.org/anthology/P19-1225/) |
| 2019 (May 23)| Multi-hop Reading Comprehension via Deep Reinforcement Learning based Document Traversal |  | QAngaroo |  | [paper](https://arxiv.org/pdf/1905.09438v1.pdf) |
| 2019 (May 13) | Coarse-Grain Fine-Grain Coattention Network For Multi-Evidence Question Answering | | WikiHop  |  | [paper](https://arxiv.org/pdf/1901.00603.pdf) |
| 2019 (Apr 10) | BAG: Bi-directional Attention Entity Graph Convolutional Network for Multi-hop Reasoning Question Answering | | WikiHop  |  | [paper](https://www.aclweb.org/anthology/N19-1032/) |
| 2019 (Apr 7) | Question Answering by Reasoning Across Documents with Graph Convolutional Networks | | WikiHop  |  | [paper](https://www.aclweb.org/anthology/N19-1240.pdf) |
| 2018 (Sep 6) | Exploring Graph-structured Passage Representation for Multi-hop Reading Comprehension with Graph Neural Networks |  | WikiHop + CWebQ |  | [paper](https://arxiv.org/pdf/1809.02040v1.pdf) |
| 2018 (Apr 16) | Neural Models for Reasoning over Multiple Mentions using Coreference | Coref-GRU |  |  | [paper](https://www.aclweb.org/anthology/N18-2007.pdf) |


#### Analysis Multi-Passage datasets:
- Jifan Chen and Greg Durrett, Understanding Dataset Design Choices for Multi-hop Reasoning, NAACL 2019, [paper](https://arxiv.org/pdf/1904.12106.pdf).
- Sewon Min, Eric Wallace, et al., Compositional Questions Do Not Necessitate Multi-hop Reasoning, ACL 2019, [paper](https://www.aclweb.org/anthology/P19-1416.pdf), [code](https://github.com/shmsw25/single-hop-rc).




