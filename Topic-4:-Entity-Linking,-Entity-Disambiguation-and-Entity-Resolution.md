__Surveys__
1. Entity Linking with a Knowledge Base: Issues, Techniques, and Solutions (TKDE 2014)

__Papers__
1. Zero-Shot Entity Linking by Reading Entity Descriptions (ACL 2019) [[Paper](https://www.aclweb.org/anthology/P19-1335.pdf)]
2. Keyphrase Overlap Relatedness for Entity Disambiguation (CIKM 2012), LSH
3. Old is Gold: Linguistic Driven Approach for Entity and Relation Linking of Short Text (NAACL 2019), with Relation Linking
4. Improving Entity Linking by Modeling Latent Relations between Mentions (ACL 2018)
5. Entity Linking for Tweets (ACL 2013)
6. ZeroER: Entity Resolution using Zero Labeled Examples (SIGMOD 2020)
7. A Comprehensive Benchmark Framework for Active Learning Methods in Entity Matching (SIGMOD 2020)

__Global Coherence__
1. Relational Inference for Wikification (ACL 2013)
2. Robust Disambiguation of Named Entities in Text (EMNLP 2011)
3. Liege: Link Entities in Web Lists with Knowledge Base (KDD 2012)
4. Collective entity linking in web text: A graph-based method (SIGIR 2011)
5. Collective Annotation of Wikipedia Entities in Web Text (KDD 2009)
6. Local and Global Algorithms for Disambiguation to Wikipedia (ACL 2011)
7. Learning entity representation for entity disambiguation (ACL 2013)
8. Robust named entity disambiguation with random walks (Semantic Web 2018)
9. Graph ranking for collective named entity disambiguation (ACL 2014)
10. Personalized page rank for named entity disambiguation (ACL 2015)
11. Collective entity resolution with multi-focal attention (2016)
12. To link or not to link? a study on end-to-end tweet entity linking (NAACL 2013)
13. An entity-topic model for entity linking (EMNLP 2012)
14. Deep joint entity disambiguation with local neural attention (EMNLP 2017)
15. Improving entity linking by modeling latent relations between mentions (ACL 2018)
16. Neural Collective Entity Linking Based on Recurrent Random Walk Network Learning (IJCAI 2019), introduces external knowledge to model the semantic interdependence between different EL decisions
17. ELDEN: Improved Entity Linking using Densified Knowledge Graphs (NAACL-HLT 2018) [[Paper](https://www.aclweb.org/anthology/N18-1167.pdf)][[Code](https://github.com/priyaradhakrishnan0/ELDEN)], supervised EL system

__Relax the Global Coherence Assumption__
1. Joint entity linking with deep reinforcement learning (WWW 2019), reinforcement learning
2. Joint Learning of Local and Global Features for Entity Linking via Neural Networks (COLING 2016), CNN+RNN
3. Learning Dynamic Context Augmentation for Global Entity Linking (2019), reinforcement learning
4. Pair-Linking for Collective Entity Disambiguation: Two Could Be Better Than All (TKDE 2018)

__Joint NER and EL__

<img src="https://github.com/heathersherry/Knowledge-Graph-Tutorials-and-Papers/blob/master/figures/joint%20NER%20and%20EL.png" width="400"/>

<img src="https://github.com/heathersherry/Knowledge-Graph-Tutorials-and-Papers/blob/master/figures/joint_NER_EL.png" width="800"/>

1. Joint Learning of Named Entity Recognition and Entity Linking (ACL 2019) [[Paper](https://www.aclweb.org/anthology/P19-2026.pdf)]
2. Re-ranking for joint named-entity recognition and linking (CIKM 2013) [[Paper](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.398.9086&rep=rep1&type=pdf)]
> * The reranking model then chooses among the set of all possible mention and entity link labelings for the whole phrase to determine the best choice.
> * It can use features for known relationships between the television channel ABC and the television program The_View to encourage these as outputs.
> * For efficiency, we use the pipeline models to prune the set of all possible candidate mentions and entity links to a manageable size while maintaining high recall. The reranking model can then use more sophisticated features for collective classification over this pruned set.
> * Rely on existing NER tools. Only NER is beneficial to EL, not vice versa.
3. To link or not to link? a study on end-to-end tweet entity linking (NAACL 2013)
> * Only suitable for short-text such as tweets.
4. Joint entity recognition and disambiguation (EMNLP 2015) [[Paper](https://www.aclweb.org/anthology/D15-1104.pdf)]
> * NER is beneficial to EL. EL is also beneficial to NER.
> * Supervised EL system
5. J-nerd: joint named entity recognition and disambiguation with rich linguistic features (TACL 2016) [[Paper](https://www.aclweb.org/anthology/Q16-1016.pdf)]
> * Supervised, non-linear probabilistic graphical model that captures mention spans, mention types, and the mapping of mentions to entities in a knowledge base.

__Entity Embeddings (Pre-trained)__
1. Wembedder: Wikidata entity embedding web service [[Intro](https://arxiv.org/pdf/1710.04099.pdf)] [[Github](https://github.com/fnielsen/wembedder)]
2. Pre-trained embeddings for Wikidata [[Link](https://torchbiggraph.readthedocs.io/en/latest/pretrained_embeddings.html)]
3. Pre-trained embeddings [[Link](http://139.129.163.161/index/toolkits)]
> * 100-dimention and 50-dimention, parsed by numpy.memmap. However, I can only read one float (instead of a vector) for each entity. No sure whether there is mistake.

__Notes__
1. Candiate Entity Ranking: https://www.jianshu.com/p/90e2c7a5c9f5
2. http://nlpprogress.com/english/entity_linking.html
3. Recent Trend for Entity Linking [[Notes](https://github.com/izuna385/EntityLinking_RecentTrend)]