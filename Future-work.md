# Algorithms to try

## Rescal

Paper: http://www.cip.ifi.lmu.de/~nickel/data/paper-icml2011.pdf 
Code: https://github.com/mnick/rescal.py

## TransE

Paper: https://papers.nips.cc/paper/5071-translating-embeddings-for-modeling-multi-relational-data.pdf 
Code: https://github.com/glorotxa/SME 
Maybe: https://github.com/thunlp/TensorFlow-TransX or https://github.com/kaharjan/TransE-1 

## Deep Walk

Paper: https://academic.oup.com/bioinformatics/article/33/17/2723/3760100 
Code: https://github.com/bio-ontology-research-group/walking-rdf-and-owl 

## Link Prediction methods

https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5737627/ 

# Co-occurrence scoring

## Re-compute entity and relations counts

Compute counts in the same way as implemented in STRING, DISEASES, etc.
Work will be based on [annotated corpus](https://ftp.ncbi.nlm.nih.gov/pub/lu/PubTator/BioC/) and publication years of associated papers.

## Try out context-aware co-occurrence scoring via CoCoScore

Code is available here: https://github.com/JungeAlexander/cocoscore
This could also be combined with scores returned by logistic regression model trained on dependency paths.



