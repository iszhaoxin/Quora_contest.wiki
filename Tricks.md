### Heuristic information

1. 文内の単語距離を考える必要ある
 - n-gramで単語の距離を考える
 - 構造的に繋がりがある単語のみで距離を考える

2. Syntax Semantic Sub-word POS Dependency

3. 強い感情を持っている文はネガティブ


### Data augmentation in NLP

1. [Data Noising as Smoothing in Neural Network Language Models](https://arxiv.org/abs/1703.02573)

2. [PCA Whitening](http://ufldl.stanford.edu/tutorial/unsupervised/PCAWhitening)

3. Dropout 

4. Batch normaiization

5. [Data nosing as smoothing in neural language model](https://arxiv.org/abs/1703.02573) (言語モデルでのデータ増強を紹介する論文)

### Imbalance strategy

1. Balance the geometry space: [Towards Understanding the Geometry of Knowledge Graph Embeddings](https://adi-sharma.github.io/files/acl18_kg_geometry_paper.pdf)

2. Learn linear mapping matrix to subspace

### Fine－tuning

1. Early stopping

2. Learning rate decay

3. [Universal Language Model Fine-tuning for Text Classification](https://arxiv.org/abs/1703.02573)
- Fine-tuning tricks for LM domain-specific language model
  - Discriminative fine-tuning
  - Slanted triangular learning rates
- Fine-tuning tricks for text classification task
  - Concat pooling : concat different hidden layer ouput to one
  - Gradual unfreezing : freeze the updating of parameters gradually by layers with time
  - BPTT for text classification : for large document classification
  - Bi-LSTM

  - [Best activation function in nlp is swish](https://aclanthology.coli.uni-saarland.de/papers/D18-1472/d18-1472)


