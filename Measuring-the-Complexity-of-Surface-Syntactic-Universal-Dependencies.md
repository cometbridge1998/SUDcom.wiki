# Introduction

### The SUD schema
Surface Syntactic Universal Dependencies (**SUD**) is an alternative annotation schema to Universal Dependency (**UD**). SUD prioritizes the criteria of dependency-based surface syntax mainly in two ways: 
* First, contrarily to UD, function words (auxiliary verbs, prepositions etc) instead of content words (nouns, adjectives and lexical verbs etc ) are assigned by SUD as heads. 
* Second, in SUD the relation labels are unified according to their function i. e. words and constructions fulfilling the same function receive in SUD the same label no matter their Part-of-Speech type. 

After converting the dependency direction of auxiliary verb (function word) and lexical verb (content word), SUD attaches the subject and all modifiers on the auxiliary verb, while letting arguments except the subject remain on the lexical verb. Besides, under the **dependency length minimization principle** SUD attaches each conjunct to its closest neighbor conjuncts, i. e. in the expression A, B and C, C is dependent on B and B on A. Both of these two changes, distributing the dependents among the auxiliary and lexical verbs and attaching conjunct to its closest neighbor, should from principle lead to a **deeper** and **decentralized** syntactic structure as the flatter and centralized of UD. 


### Syntactic complexity measures
The readableness of a text is usually measured by lexical diversity and syntactic complexity. Most of the established measures for syntactic complexity apply methods from graph theory like distance measures and centrality measures in analyzing dependency trees. For example, **average dependency distance** (Oya 2011) calculates the average distance of each token to its head. The **centrality score** of each token reveals its influence in the syntactic structure. For simpler sentences, the average dependency distance is expected to be smaller and the score of outdegree centrality lower. 

The purpose of this project is to reflect the difference between SUD and UD schema with syntactic complexity measures. As discussed above, the syntactic structure under SUD is expected to be deeper (larger height of the dependency tree) and decentralized (evener distribution of centrality). But this assumption hasn’t been tested on empirical data yet. Does SUD really reduce the average dependency distance and so better satisfy the dependency length minimization principle? To what extent does SUD reduce the over centrality of the content words in distributing the dependents between content words and function words?


