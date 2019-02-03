## Background Information

### Brief Introduction to Language Modeling
The term *language model* according to [1] is a probability distribution that captures the statistical regularities of the generation of language.

In other words, a language model 'assigns' a probability to a sequence of words. A good language model will be likely to assign a higher probability to the sequence of words that are likely to appear together. For example, in a context of Java source code: 

P(`public static void main`)>P(`public static void =`).

As a result 

$$P(w_1,w_2,..,w_n)=P(w_1,w_2,..,w_{n-1})*P(w_n|w_1,w_2,..,w_{n-1})$$
$$P(w_n|w_1,w_2,..,w_{n-1})=\frac{P(w_1,w_2,..,w_n)}{P(w_1,w_2,..,w_{n-1})}$$

Since approximation of long words sequences may be expensive and require a lot of data, N-gram approach is normally used to approximate these probabilities \cite{langmodels99}.

N-gram approach makes an assumption that the occurrence of any word in a sequence depends only on N-1 previous tokens.

Thus, for example, for N=1, this assumption means that all the words occur independently. Clearly, this approach is not good because it does not take into account the context of the words at all. For the context of the words to be considered N should be equal to 2, 3 or more.

For example, for 3-gram model the probability of the occurrence of the n-th word can be written as following:

$$P(w_n|{w_{n-1},w_{n-2}})=\frac{P(w_n, w_{n-1},w_{n-2})}{P(w_{n-1},w_{n-2})}$$

### Brief Introduction to Neural Networks and Deep Learning
******************           Weights, activations, loss function, training, training/validation set, overfitting      **********

### Using Recurrent Neural Networks (RNN) for Language Modeling
******************           Here we explain the architecture of RNN and how it exploits the sequential nature of text data       **********

### Long Short Term Memory Networks (LSTM)
******************           Explain about long-distance context, forgetting of RNN, briefly explain LSTM and show pictures from [3]     ************

#### References
[1]  Jay  M. Ponte and W.  Bruce  Croft.   A  language modeling approach to information re-trieval.   InProceedings of the 21st Annual International ACM SIGIR Conference on Re-search and Development in Information Retrieval, SIGIR ’98, pages 275–281, New York, NY, USA, 1998. ACM.

[2]  Fei Song and W. Bruce Croft.   A general language model for information retrieval.   InProceedings of the Eighth International Conference on Information and Knowledge Management, CIKM ’99, pages 316–321, New York, NY, USA, 1999. ACM.

[3] http://colah.github.io/posts/2015-08-Understanding-LSTMs/

[] Graves A. (2012) Long Short-Term Memory. In: Supervised Sequence Labelling with Recurrent Neural Networks. Studies in Computational Intelligence, vol 385. Springer, Berlin, Heidelberg

[] Hochreiter, Sepp, and Jürgen Schmidhuber. "Long short-term memory." Neural computation 9.8 (1997): 1735-1780.