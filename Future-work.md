# Future work

#### Language modeling

- Typo Fixing. Misspelled words also increase the vocabulary size. Currently done based on the heuristic used for same-case splitting as well as Levenstein distance between a word and possible fixes. Related papers: **TBD**
- Consider words like *Café* and *Naїve* as English by replacing non-asci characters with asci ones [(Issue link)](https://github.com/hlibbabii/log-recommender/issues/16)
- Consider using a separate Neural network for word splitting as proposed in [Splitting source code identifiers using Bidirectional LSTM Recurrent Neural Network](https://arxiv.org/abs/1805.11651) and check against the benchmark (manually_tagged_splittings.txt). 

##### Support of other programming languages

In our work, we used the Alamanis dataset [1] that consisted of projects written in Java. Although this research was language specific, we believe that our approach is transferable to other imperative programming languages. The only language-specific part of the project is the parser, whereas other steps are general. Given the fact that there is a great number of parsers available for different programming languages, adding support for another one should not be a problem.

#### Classifiers

##### Generation of text for log statement

#### Plugin for IDE
