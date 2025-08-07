# Introduction

### The SUD schema
Surface Syntactic Universal Dependencies (**SUD**) is an alternative annotation schema to Universal Dependency (**UD**). SUD prioritizes the criteria of dependency-based surface syntax mainly in two ways: 
* First, contrarily to UD, function words (auxiliary verbs, prepositions etc) instead of content words (nouns, adjectives and lexical verbs etc ) are assigned by SUD as heads. 
* Second, in SUD the relation labels are unified according to their function i. e. words and constructions fulfilling the same function receive in SUD the same label no matter their Part-of-Speech type. 

After converting the dependency direction of auxiliary verb (function word) and lexical verb (content word), SUD attaches the subject and all modifiers on the auxiliary verb, while letting arguments except the subject remain on the lexical verb. Besides, under the **dependency length minimization principle** SUD attaches each conjunct to its closest neighbor conjuncts, i. e. in the expression A, B and C, C is dependent on B and B on A. Both of these two changes, distributing the dependents among the auxiliary and lexical verbs and attaching conjunct to its closest neighbor, should from principle lead to a **deeper** and **decentralized** syntactic structure as the flatter and centralized of UD. 


### Syntactic complexity measures
The readableness of a text is usually measured by lexical diversity and syntactic complexity. Most of the established measures for syntactic complexity apply methods from graph theory like distance measures and centrality measures in analyzing dependency trees. For example, **average dependency distance** (Oya 2011) calculates the average distance of each token to its head. The **centrality score** of each token reveals its influence in the syntactic structure. For simpler sentences, the average dependency distance is expected to be smaller and the score of outdegree centrality lower. 

### Purpose of the SUDcom project
The SUDcom project attempts to quantitatively measure the difference between SUD and UD schema on syntactic complexity. As discussed above, SUD schema is expected to produce deeper (larger height of the dependency tree) and decentralized (evener distribution of centrality) syntactic structure than UD. But this assumption still lacks empirical evidence. Therefore SUDcom project carries out an experiment to test the following three hypotheses:

* _Hypothesis a_: The syntactic trees under SUD schema are **deeper** than those under UD schema.

* _Hypothesis b_: SUD schema reduces the average **dependency distance** and so better satisfies the dependency length minimization principle. 

* _Hypothesis c_: SUD schema reduces the **centrality** of the content words in distributing the dependents between content words and function words. 


# Literature

* Marie-Catherine de Marneffe, Christopher Manning, Joakim Nivre, and Daniel Zeman (2021). [Universal Dependencies](https://doi.org/10.1162/coli_a_00402). Computational Linguistics 47(2): 255–308.
* Kim Gerdes, Bruno Guillaume, Sylvain Kahane, and Guy Perrier. 2018. [SUD or Surface-Syntactic Universal Dependencies: An annotation scheme near-isomorphic to UD](https://aclanthology.org/W18-6008/). In Proceedings of the Second Workshop on Universal Dependencies (UDW 2018), pages 66–74, Brussels, Belgium. Association for Computational Linguistics.
* Andreas Blombach, Stephanie Evert, Fotis Jannidis, Leonard Konle, Steffen Pielström and Thomas Proisl. 2022. [Exploring Lexical Complexities](https://dh2022.dhii.asia/dh2022bookofabsts.pdf) In Digital Humanities 2022. Conference Abstracts, 130–34. Tokyo.
* Masanori Oya. 2021. [Three Types of Average Dependency Distances of Sentences in a Multilingual Parallel Corpus](https://aclanthology.org/2021.paclic-1.69/). In Proceedings of the 35th Pacific Asia Conference on Language, Information and Computation, pages 652–661, Shanghai, China. Association for Computational Lingustics.

[The Universal Dependency Project](https://universaldependencies.org/)

[The Surface Syntactic Universal Dependencies Project](https://surfacesyntacticud.org/)

[Toolkit for measuring text complexity](https://github.com/tsproisl/textcomplexity.git)