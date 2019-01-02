## Data Preprocessing

### Tokenization
**TBD**


### Reducing vocabulary

When talking about **vocabulary** in NLP, we understand the number of unique tokens in a corpus (TBD source). 

In the source code we can see a great amount of words that occur often across the projects. For example, language key words (`while`, `private`, `int`, etc.), names of common library methods (`compareTo`, `split`, `toString`, etc.), common identifier names (`counter`, `i`, `tmp`, etc.). N most often worms make up k % of all vocabulary size. 

However, there are words that are more project-specific , which significantly increase the vocabulary size when the vocabulary grows. Some examples may include:
- Less common compound identifier names (`__new_class_creator`, `PlaybackClassListenerFailure`, etc.)
- Domain or project- specific terms (`VanillaOption`, `dnaAnalyzer`)
- Words in languages other than English, including tokens that include non-asci characters (`comentario`, `ввести`)
- Automatically generated numbers (`0xff3434`, `2342423424L`)
- Words that do not exist in natural language dictionaries due to typos (`Assigment`)

The graph below shows the dependency of vocabulary size on the size of size of the corpus

**TBA**

For language modeling and classification tasks, the vocabulary size of a few milllions is significant, compared to the gain we het from increasing of the size of the project. It would be good to be able to scale the taks for larger curpus sizes but at the same time to keep the vocabulaary size reasonable.

We consider three ways how we could reduce the vocabulary size of the corpus.




#### Reducing non-English vocabulary

Normally, when writing code, English words are used to name identifiers. However, despite being a common practise, it is not always the case. Moreover, when doing language modeling we consider comments and string literals. Here even much more non-English words can be seen, including those ones that consist of non-asci characters.

We proceed as following: we remove 'non-English files' from the corpus and replace remaining 'non-English words' with placeholders.

To do this we need to define what we call a 'non-English word' and 'non-English file'

A word is *non-English* if:

- it is not found in the English dictionaries **AND**
- It is found in at least one of Non-English Dictionaries **AND**
- It has more than 3 letters

**OR**

- It contains Non-asci characters (Note, according to the definition, at the moment for simplicity words like *Café* and *Naїve* are considered *non-English*).

Whether a file is *non-English* is checked as following:

The number and the percentage of non-English words are counted separately for identifiers, comments, string literals and compared with certained defined thresholds.   

The thresholds were found out empirically. ** More details and exact values TBA**

In the files that remained: 
- Non-English words are replaced with a `<non-English>` placeholder. 
- Blocks of non-English text are replaced with a `<non-eng-contents>` placeholder. This is often the case in comments or string literals.

##### Dictionaries Used:
**TBA**

**Graph TBA**


#### Cutting off unfrequently used words
Simple but effective technic to keep the vocabulary size limited is to replace all infrequent words with `<oov>` placeholder. We define a `min_freq` parameter. If the number of occurences of a word from the vocab is greater or equal than `min_freq`, we keep the word. In the case when we want to keeo the whole vocabulary, we set this parameter to `0`.

Below the dependency of the vocab size on the value of `min_freq` param is shown.

**TBA**

We see that already for low values of `min_freq`, the vocabulary is reduced significantly. We want to find a trade of between the recused size of the vocabulary and the amount of data lost.

The graph below shows the dependency of the number oov tokens in the corpus after removing infrequent words depending on the value of parameter `min_freq` 

**TBA** 


#### Converting tokens to lower-case

Tokens like `parser`, `Parser` and `PARSER` would normally have similar semantics. However, for the model which operates on word level, these are 3 different words and 3 different entries in the vocacbulary. Therefore it would make sense to lowercase all the letter and preserve information about capitalization. In this case the tokens above would be converted as following:
- `parser` -> `parser` (without changes)
- `Parser` -> `<capitalized> parser`
- `PARSER` -> `<uppercase> parser`


#### Word splitting


##### Basic splitting
Splitting using a few trivial algorithms

- `camelCase` -> `camel case`
- `snake_case` -> `snake case`
- splitting with numbers: `cpp2java` -> `cpp 2 java`
- number splitting: `123e-1` -> `1 2 3 <e> - 1`

##### Same case splitting

###### Custom heuristics

`samecasesplitting` -> `same case splitting` 

Currently, a heuristic that chooses a splitting amoung the set of all possible splittings is uded. The heuristic favours splittings with the following properties: 
- resulting subwords should occur individually as often as possible in the dataset
- the length of the subwords should be close to the average length of words in vocabulary (~ 5 in our case) with more penalty for shorter words

###### BPE

**TBA**

###### same-case splitting benchmarking

**TBA**

##### Split words representation

After the word is split into subwords, it needs to be represented in some way. Subwords could not be just separated with a space because they are semantically different from separate words. Moreover, the informaton that subwords belong to one word would be lost, and it would not be possible to restore the original data. Therefore the representation should be unambiguious (meaning there should be only one way to convert it back to the original word) and consise in terms of number of tokens that are needed.

The following two methods are proposed:

###### Using subword separators

The general idea is to insert a separator before every subword. The type of separator is different depending on how the subword that follows the separator was connected to the subword that goes before. Obviously, the separator after the last subword is not needed. The separator before the first subword can be omited as well unless there are leading underscore(s).
If some subwords are capitalized/upper-cased, the corresponding placeholders are inserted.

Below it is shown how the word `test_BestPlay|er|s_mod|if|ied` will be represented. `|` shows where the word would be split by a same-case splitting methods.

```
test <us_sep> <cap> best <cc_sep> play <sc_sep> er <sc_sep> s <us_sep> mod <sc_sep> if <sc_sep> ied
```

###### Using subword boundaries

The general idea of this approach is not to put separators between the subwords that were separated by same-case splitting methods, while everything else remains the same. However for this to work, word borders should be add to the beginning and to the end. The end-boundary is always the same, whereas for the beginning boundary the separator is used.

For the same example `test_BestPlay|er|s_mod|if|ied` the representation would be the following:

```
<cc> test <us> <cap> best <cc> play er s <us> mod if ied </cc>
```

** For more examples of how different words are represented see: ** https://github.com/hlibbabii/log-recommender/wiki/Subword-representation

Below for different vocab sizes you can see the difference between number of tokens in the corpus when using two mentioned above representations.
**Graph TBA**

Later we will discuss the difference between represenations from the perspective of language model training.

https://github.com/hlibbabii/log-recommender/wiki/Subword-represenattaion


### Future work regarding data preprocessing (ordered by priority)
- Typo Fixing. Misspelled words also increase the vocabulary size. Currently done based on the heuristic used for same case splitting as well as Levenstein dsitance between a word and possible fixes. Related papers: **TBD**
- Consider words like *Café* and *Naїve* as English by replacing non-asci characters with asci ones [(Issue link)](https://github.com/hlibbabii/log-recommender/issues/16)
- Consider using a separate Neural network for word splitting as proposed in [Splitting source code identifiers using Bidirectional LSTM Recurrent Neural Network](https://arxiv.org/abs/1805.11651) and check against benchmark (manually_tagged_splittings.txt). 
- Technical:
  - Resolving unicode decode errors [(Issue link)](https://github.com/hlibbabii/log-recommender/issues/15)


  ** For technical details see:**  https://github.com/hlibbabii/log-recommender/wiki/Preprocessing-params
