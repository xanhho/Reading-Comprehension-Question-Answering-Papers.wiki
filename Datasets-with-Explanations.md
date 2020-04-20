### List of Datasets with Explanations

####  Two different types of Explanations:
 * **Introspective Explanation**: how a decision is made
 * **Justification Explanation**: collections of evidence to support the decision

- Following Danqi Chen, we have four answer types: 
  * Cloze test
  * Multiple choice
  * Span extraction
  * Free answering

| Year | Dataset | Task | Size | Source | Web/Paper | Answer type                                                                  | Explanation type | Similar datasets |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
|2019| RC-QED | RC | 12k | Wikipedia |[web](https://naoya-i.github.io/rc-qed/), [paper](https://arxiv.org/pdf/1910.04601.pdf)| Multiple choice  | Justification and Introspective | HotpotQA |
|2019| CoS-E | QA | 19k |  |[web](https://github.com/salesforce/cos-e), [paper](https://arxiv.org/pdf/1906.02361.pdf)| Multiple choice  | Introspective | |
|2018| HotpotQA | RC | 113k | Wikipedia |[web](https://hotpotqa.github.io/), [paper](https://arxiv.org/pdf/1809.09600.pdf)| Span extraction | Justification | |
|2018| FEVER | Fact checking | 185k | Wikipedia |[web](https://github.com/awslabs/fever), [paper](https://www.aclweb.org/anthology/N18-1074.pdf)|  | Justification | |
| 2016 | Science exam QA | QA | 363 |  | [paper](https://www.aclweb.org/anthology/C16-1278.pdf) | Multiple choice | Introspective | |