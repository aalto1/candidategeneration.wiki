# Abstract

Complex ranking functions are able to improve search engines effectiveness but are known to entail remarkable efficiency issues. To face those challenges modern search engines have adopted a coarse-to-fine evaluation model known as cascading rankers. This model consist of a layered sequence of pruning and ranking functions, that selectively processing query relevant documents, guarantee high effectiveness and performances. 
A recent work by Wang et al.\cite{long:qiwang} showed that using an additional indexing layer, based on a query distribution and a language model, is possible to efficiently generate high quality candidates for the further layers in the cascade. In this paper we expand their framework including term’s proximity and query independent scores. Using a quality and language model we have built two indexing structures, one for proximity and one for HIT score. We have used those structures to build an additional ranking layer to quickly retrieve promising documents showing that those features are crucial to increase result quality even further. 
We have provided an extensive end to end comparison with the state-of-the art learning to rank algorithms showing that our candidate generator achieve a comparable retrieval effectiveness in a fraction of the time. 

#Layout
We build our additional layer using four strucutre:

- Single Term Inverted Index
- Bigram Inverted Index
- D-Bigram Inverted Index
- Hit Score Inverted Index

![](https://github.com/aalto1/PredictiveIndex/blob/master/bigramssets_small.png)



#Elements
## Collecting Statistics
- Globals 
- f
- f
