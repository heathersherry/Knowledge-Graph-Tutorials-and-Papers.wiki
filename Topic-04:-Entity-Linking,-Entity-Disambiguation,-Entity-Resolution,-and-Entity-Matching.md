__Surveys and Analysis__
1. Entity Linking with a Knowledge Base: Issues, Techniques, and Solutions (TKDE 2014) 🌟
2. Neural Entity Linking: A Survey of Models based on Deep Learning (2020) [[Paper](https://arxiv.org/pdf/2006.00575.pdf)]
> * a survey of state-of-the-art neural entity linking models
> * a survey of entity embedding techniques;
> * a discussion of recent domain-independent (zero-shot) and cross-lingual EL approaches;
> * a survey of EL applications to modeling word representations.
3. Error analysis of the well known DeepED model [[Link](https://github.com/dalab/deep-ed)]

## Entity Linking and Entity Disambiguation
__General Papers__
1. Zero-Shot Entity Linking by Reading Entity Descriptions (ACL 2019) [[Paper](https://www.aclweb.org/anthology/P19-1335.pdf)][[Code and Datasets](https://github.com/lajanugen/zeshel)]
2. Keyphrase Overlap Relatedness for Entity Disambiguation (CIKM 2012), LSH 🌟
3. Old is Gold: Linguistic Driven Approach for Entity and Relation Linking of Short Text (NAACL 2019), with Relation Linking
4. Improving Entity Linking by Modeling Latent Relations between Mentions (ACL 2018)
5. Entity Linking for Tweets (ACL 2013)
6. Pangloss: Fast Entity Linking in Noisy Text Environments (KDD 2018) [[Presentation](https://www.kdd.org/kdd2018/accepted-papers/view/pangloss-fast-entity-linking-in-noisy-text-environments)] 🌟
7. THINKER - Entity Linking System for Turkish Language (TKDE 2018) 🌟
8. SHINE+: A General Framework for Domain-Specific Entity Linking with Heterogeneous Information Networks (TKDE 2018) 🌟


__Global Coherence__
1. Relational Inference for Wikification (ACL 2013)
2. Robust Disambiguation of Named Entities in Text (EMNLP 2011)
3. Liege: Link Entities in Web Lists with Knowledge Base (KDD 2012)🌟
4. Collective entity linking in web text: A graph-based method (SIGIR 2011)
5. Collective Annotation of Wikipedia Entities in Web Text (KDD 2009)🌟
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
18. KBPearl: A Knowledge Base Population System Supported by Joint Entity and Relation Linking (VLDB 2020) [[Paper](http://www.vldb.org/pvldb/vol13/p1035-lin.pdf)], with relation linking 🌟
19. Joint Embedding in Named Entity Linking on Sentence Level [[Paper](https://arxiv.org/pdf/2002.04936.pdf)]


__Relax the Global Coherence Assumption__
1. Joint entity linking with deep reinforcement learning (WWW 2019) [[Paper](https://arxiv.org/pdf/1902.00330.pdf)]
> Reinforcement learning, apply LSTM to be able to maintain long term memory for previous decisions.
2. Learning Dynamic Context Augmentation for Global Entity Linking (DCA, ACL 2019) [[Paper]](https://www.aclweb.org/anthology/D19-1026.pdf)
> Reinforcement learning, previous decisions are collected as dynamic context to improve the following predictions.
3. Global Entity Disambiguation with Pretrained Contextualized Embeddings of Words and Entities (2020) [[Paper]](https://www.researchgate.net/profile/Ikuya_Yamada/publication/340461536_Global_Entity_Disambiguation_with_Pretrained_Contextualized_Embeddings_of_Words_and_Entities/links/5e8b538fa6fdcca789fbc854/Global-Entity-Disambiguation-with-Pretrained-Contextualized-Embeddings-of-Words-and-Entities.pdf)
> * BERT+MLM.
> * Note: Paper 1,2,3 address ED as a sequential decision task that disambiguates mentions one by one, and uses words and already disambiguated entities to disambiguate new mentions.
4. Joint Learning of Local and Global Features for Entity Linking via Neural Networks (COLING 2016), CNN+RNN
5. Pair-Linking for Collective Entity Disambiguation: Two Could Be Better Than All (TKDE 2018) 🌟
6. KBPearl: A Knowledge Base Population System Supported by Joint Entity and Relation Linking (VLDB 2020) 🌟

Some related works:
1. Evaluating the Impact of Knowledge Graph Context on Entity Disambiguation Models (CIKM 2020, short) [[Paper]](https://arxiv.org/pdf/2008.05190.pdf)
> Employ SPASQL to fetch triples of target entities and incorporate the triples as kg context in pre-trained ED models. DCA is used as baselines on the AIDA-CONLL dataset.

__Entity Linking with Type Info__

<img src="https://github.com/heathersherry/Knowledge-Graph-Tutorials-and-Papers/blob/master/figures/EL_with_type.png" width="400"/>

1. Improving Entity Linking through Semantic Reinforced Entity Embeddings (ACL 2020) [[Paper]](https://www.aclweb.org/anthology/2020.acl-main.612.pdf) [[Data and Code]](https://github.com/fhou80/EntEmb/) [[Details]](https://github.com/heathersherry/Knowledge-Graph-Tutorials-and-Papers/issues/1)
> * Fine-grained semantic types of entities can let the linking models learn contextual commonality about semantic relatedness.
> * fine-grained semantic words appear frequently as apposition (e.g., _Defense contractor_ Raytheon), coreference (e.g., the _company_) or anonymous mentions (e.g., _American defense firms_). These fine-grained types of entities can help capture local contexts and relations of entities.
2. Improving Entity Linking by Modeling Latent Entity Type Information (AAAI 2020) [[Paper](cuiqingcai.com/977.html)]
> * Conduct error analysis of the well known DeepED1 model (Ganea and Hofmann 2017) on the development set of AIDA-CoNLL, and found that more than half of their error cases fall into the category of type errors where the predicted entity’s type is different from the golden entity’s type.
> * Inject latent entity type information into the entity embeddings by modeling the immediate context surrounding the mention.
> * Apply pre-trained BERT to represent the entity context.
3. A joint model for entity analysis: Coreference, typing, and linking (TACL 2014)
4. Joint entity recognition and disambiguation (EMNLP 2015)
5. J-nerd: joint named entity recognition and disambiguation with rich linguistic features (TACL 2016)
> * Paper 3,4,5 integrate type information into the entity linking task by jointly NER+EL, which captures the mutual dependency between them using structured CRF. These methods mainly differ in the design of hand-engineered features.
6.  Joint learning of named entity recognition and entity linking. (ACL: Student Research Workshop, 2019)
> * Multi-task learning using learned features by extending Stack-LSTM.

__Joint NER and EL__

<img src="https://github.com/heathersherry/Knowledge-Graph-Tutorials-and-Papers/blob/master/figures/joint%20NER%20and%20EL.png" width="400"/>

<img src="https://github.com/heathersherry/Knowledge-Graph-Tutorials-and-Papers/blob/master/figures/joint_NER_EL.png" width="800"/>

1. Joint Learning of Named Entity Recognition and Entity Linking (ACL 2019) [[Paper](https://www.aclweb.org/anthology/P19-2026.pdf)] 
> * Multi-task learning of NER and EL based on Stack-LSTM approach.
> * Supervised EL system with learned features.
> * Future extension: training entity contextual embeddings and extend it to be cross-lingual.
2. Re-ranking for joint named-entity recognition and linking (CIKM 2013) [[Paper](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.398.9086&rep=rep1&type=pdf)]
> * The reranking model then chooses among the set of all possible mention and entity link labelings for the whole phrase to determine the best choice. It can use features for known relationships between the television channel ABC and the television program The_View to encourage these as outputs. For efficiency, we use the pipeline models to prune the set of all possible candidate mentions and entity links to a manageable size while maintaining high recall. The reranking model can then use more sophisticated features for collective classification over this pruned set.
> * Rely on existing NER tools. Only NER is beneficial to EL, not vice versa.
> * Hand-engineered features.
> * Uses a large number of heuristically obtained Noun phrase (NP) chunks and word n-grams as additional input to the EL stage.
3. To link or not to link? a study on end-to-end tweet entity linking (NAACL 2013)
> * Only suitable for short-text such as tweets.
4. Joint entity recognition and disambiguation (EMNLP 2015) [[Paper](https://www.aclweb.org/anthology/D15-1104.pdf)]
> * NER is beneficial to EL. EL is also beneficial to NER.
> * Supervised EL system.
> * Hand-engineered features.
5. J-nerd: joint named entity recognition and disambiguation with rich linguistic features (TACL 2016) [[Paper](https://www.aclweb.org/anthology/Q16-1016.pdf)] [[Code](http://download.mpi-inf.mpg.de/d5/tk/jnerd-tacl.zip)]
> * Supervised, non-linear probabilistic graphical model that captures mention spans, mention types, and the mapping of mentions to entities in a knowledge base. 
> * Hand-engineered features.
> * Relies on fully labeled training data where each tagged entity needs to have an NER and EL label.
6. A Joint Model for Entity Analysis: Coreference, Typing, and Linking (TACL 2014) [[Paper](https://www.aclweb.org/anthology/Q14-1037.pdf)] [[System](http://nlp.cs.berkeley.edu/projects/entity.shtml)] [[GitHub](https://github.com/gregdurrett/berkeley-entity)]
> * Joint learning of entity typing, EL, and coreference.
> * Hand-engineered features.
7. Contextualized End-to-End Neural Entity Linking [[Paper](https://arxiv.org/pdf/1911.03834.pdf)]
> * An end-to-end differentiable neural EL model that jointly performs MD and ED, based on BERT, while eliminating external knowledge so that we can study the impact of external knowledge to the EL model.
8. Noise-robust Named Entity Understanding for Virtual Assistants [[Paper](https://arxiv.org/pdf/2005.14408.pdf)]
> * Combining NER and EL information in a joint reranking module for noisy spoken language queries in the context of a digital voice assistant, our proposed framework improves accuracy in both tasks.
9. End-to-End Neural Entity Linking [[Paper](https://www.aclweb.org/anthology/K18-1050.pdf)]
> * The main idea is to consider all possible spans as potential mentions and learn contextual similarity scores over their entity candidates that are useful for both MD and ED decisions.

__Entity Embeddings (Pre-trained)__
1. Wembedder: Wikidata entity embedding web service [[Intro](https://arxiv.org/pdf/1710.04099.pdf)] [[Github](https://github.com/fnielsen/wembedder)] [[Web service](https://tools.wmflabs.org/wembedder/)]
> * Web service: only the "most similar" service.
2. Pre-trained embeddings for Wikidata [[Link](https://torchbiggraph.readthedocs.io/en/latest/pretrained_embeddings.html)]
3. Pre-trained embeddings [[Link](http://139.129.163.161/index/toolkits)]
> * 100-dimention and 50-dimention, parsed by numpy.memmap. However, I can only read one float (instead of a vector) for each entity. No sure whether there is mistake.

__Notes for Entity Linking__
1. Candiate Entity Ranking: https://www.jianshu.com/p/90e2c7a5c9f5
2. http://nlpprogress.com/english/entity_linking.html
3. Recent Trend for Entity Linking [[Notes](https://github.com/izuna385/EntityLinking_RecentTrend)]

## Entity Resolution, Entity Matching and Entity Alignment
__General Papers__
1. ZeroER: Entity Resolution using Zero Labeled Examples (SIGMOD 2020)🌟
2. A Comprehensive Benchmark Framework for Active Learning Methods in Entity Matching (SIGMOD 2020)🌟
3. Synthesizing Entity Matching Rules by Examples (VLDB 2018) [[PDF](http://www.vldb.org/pvldb/vol11/p189-singh.pdf)]🌟
4. Distributed Representations of Tuples for Entity Resolution (VLDB 2018) [[PDF](http://www.vldb.org/pvldb/vol11/p1454-ebraheem.pdf)]🌟
5. A Demonstration of PERC: Probabilistic Entity Resolution With Crowd Errors (VLDB 2018) [[PDF](http://www.vldb.org/pvldb/vol11/p1922-ke.pdf), demo]🌟
6. The return of JedAI: End-to-End Entity Resolution for Structured and Semi-Structured Data (VLDB 2018) [[PDF](http://www.vldb.org/pvldb/vol11/p1950-papadakis.pdf), demo] 🌟
7. CloudMatcher: A Hands-Off Cloud/Crowd Service for Entity Matching (VLDB 2018) [[PDF](http://www.vldb.org/pvldb/vol11/p2042-govind.pdf), demo]🌟
8. Robust Entity Resolution using Random Graphs (SIGMOD 2018) [[PDF](https://dl.acm.org/citation.cfm?id=3183755)] 🌟
9. Deep Learning for Entity Matching: A Design Space Exploration (SIGMOD 2018) [[PDF](http://pages.cs.wisc.edu/~anhai/papers1/deepmatcher-sigmod18.pdf)] 🌟
10. Schema-Agnostic Progressive Entity Resolution (ICDE 2018) [[PDF](http://www.dit.unitn.it/~pavel/OM/articles/Simonini_icde18.pdf)] 🌟
11. A Graph-Theoretic Fusion Framework for Unsupervised Entity Resolution (ICDE 2018) [[PDF](http://staff.ustc.edu.cn/~hexn/papers/icde18-entity-resolution.pdf)] 🌟
12. Enabling Quality Control for Entity Resolution: A Human and Machine Cooperation Framework (ICDE 2018) [[PDF](https://arxiv.org/pdf/1710.00204.pdf)] 🌟
13. Simplifying Entity Resolution on Web Data with Schema-Agnostic, Non-Iterative Matching (ICDE 2018) [[PDF](http://www.dit.unitn.it/~pavel/OM/articles/Efthymiou_icde18.pdf), short paper] 🌟
14. Rule-Based Entity Resolution on Database with Hidden Temporal Information (ICDE 2018) 🌟
15. Matching Heterogeneous Event Data (ICDE 2018) 🌟
16. Ontology-based Entity Matching in Attributed Graphs [[PDF](http://www.vldb.org/pvldb/vol12/p1195-ma.pdf), more similar to a graph paper] (VLDB 2019) 🌟
17. SystemER: A Human-in-the-loop System for Explainable Entity Resolution [[PDF](http://www.vldb.org/pvldb/vol12/p1794-qian.pdf), demo] (VLDB 2019) 🌟
18. OAG: Toward Linking Large-scale Heterogeneous Entity Graphs [[Paper](http://keg.cs.tsinghua.edu.cn/jietang/publications/KDD19-Zhang-et-al-Open_Academic_Graph.pdf), applied science track] (KDD 2019) 🌟
19. Entity Matching Meets Data Science: A Progress Report from the Magellan Project [[PDF](http://pages.cs.wisc.edu/~anhai/papers1/magellan-sigmod19.pdf), industrial track] (SIGMOD 2019) 🌟
20. EXPLAINER: Entity Resolution Explanations [[PDF](http://da.qcri.org/ntang/pubs/hilda2019.pdf), best demo] (ICDE 2019) 🌟
21. Top-K Entity Resolution with Adaptive Locality-Sensitive Hashing [[Paper](https://ieeexplore.ieee.org/document/8731463), short paper] (ICDE 2019) 🌟
22. Schema-Agnostic Progressive Entity Resolution (TKDE 2019) 🌟
23. Knowledge Translation [[Technical Report](https://arxiv.org/pdf/2008.01208.pdf)] (VLDB 2020) 🌟
24. A Benchmarking Study of Embedding-based Entity Alignment for Knowledge Graphs (VLDB 2020) 🌟
25. Crowdsourced Collective Entity Resolution with Relational Match Propagation [[Video](https://www.google.com/url?q=https://drive.google.com/open?id%3D1hoQjzDt91Cliyfeds0znodJi9qut2T5T&sa=D&ust=1587488616438000&usg=AFQjCNGUwKR9_tol6E8T_Bqsom4L4cqd3g)][[Slides](https://www.google.com/url?q=https://drive.google.com/open?id%3D1OJdgNJHFq30LUyfcVI69Bea3wkpKnbcm&sa=D&ust=1587488616438000&usg=AFQjCNHjiZE4zZ71q08MuDrUAcoetNNN0g)][[Paper](https://conferences.computer.org/icde/2020/pdfs/ICDE2020-5acyuqhpJ6L9P042wmjY1p/290300a037/290300a037.pdf)] (ICDE 2020) 🌟
26. A Comprehensive Benchmark Framework for Active Learning Methods in Entity Matching [[Paper](https://doi.org/10.1145/3318464.3380597)] (SIGMOD 2020) 🌟
27. ZeroER: Entity Resolution using Zero Labeled Examples [[Paper](https://doi.org/10.1145/3318464.3389743)] (SIGMOD 2020) 🌟
28. Towards Interpretable and Learnable Risk Analysis for Entity Resolution [[Paper](https://doi.org/10.1145/3318464.3380572)] (SIGMOD 2020) 🌟
29. Entity Matching in the Wild: a Consistent and Versatile Framework to Unify Data in Industrial Applications [[Paper](https://doi.org/10.1145/3318464.3386143)] (SIGMOD 2020, industry track) 🌟
30. REA: Robust Cross-lingual Entity Alignment Between Knowledge Graphs (KDD 2020)
31. r-HUMO: A Risk-Aware Human-Machine Cooperation Framework for Entity Resolution with Quality Guarantees (TKDE 2020) 🌟
32. Efficient Entity Resolution on Heterogeneous Records (TKDE 2020) 🌟
