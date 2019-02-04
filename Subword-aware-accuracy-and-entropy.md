Model can have better performance only because the dataset was preprocessed in such a way that there are more tokens that are easy to guess. For example using normal accuracy for case with splitting and without. 
If the model fails to guess the word convertToStringFast,  this won't contribute to the overall accuracy anyhow whereas with split words guessing at least one word will improve the accuracy.

> How do we calculate subword-aware cross-entropy
> 
> How do we calculate subword-aware accuracy