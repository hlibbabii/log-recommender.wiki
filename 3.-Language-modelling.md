## Language model building

-Experimenting with params :heavy_check_mark:

#### Improvements
##### Cache Component :heavy_check_mark:
##### Read input in 2 directions

## Applying language model to logging
- Sequence to sequence translation
- Retraining the last layers of language model to create a classifier

**Questions**:

- Do we need to modify our language at all? It should have learned logging already.
- Do we need to preprocess log statement somehow during parsing, to make it easier for the model to be trained (the way log-extractor worked)