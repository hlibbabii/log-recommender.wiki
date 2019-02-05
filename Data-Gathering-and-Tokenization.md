## Data Gathering and Tokenization

In our work we use Allamanis et al's corpus [1] with more than 14k projects from github.


TTo perfform tokenization, i.e splitting the text into tokens, we do the following steps:

* Step 1: extracting numbers with the folowing REGEX that are not surrounded by alphanumeric literals:
```
'-?(?:0x[0-9a-fA-F]+[lL]?|[0-9]+[lL]?|
	(?:[0-9]*\.[0-9]+|[0-9]+(?:\.[0-9]*)?)
(?:[eE][-+]?[0-9]+)?[fFdD]?)'
```

* Step 2: extracting of the following 2 character special tokens:
```
["/*", "*/", "==", "!=", "**", "//", "++", "--", "+=", "-=", "/=", 
"*=", "%=", "<=", ">=", "^=", "&=", "|=", ">>", "<<", "&&", "||" ]
```

* Step 3: splitting the rest of the text by the following 1 character special tokens preserving them
```
[ "+", "*", "!", "/", ">", "<", "=", "{", "}", "[", "]", ",", ".", "-", "?", ":", 
"(", ")", ";", '"', "&", "|", "\\", "@", "#", "$", "'", "~", "%", "^", "\\", "\t", "\n"]
```

* Step 4: splitting by whitespaces without preserving them

#### Example.

Given the following input:
```
"back2backPercent+= 0.1e+2f*percent;\n"
```

After step 1
```python
["back2backPercent+= ", "0.1e+2f", "*percent;\n"]
```

After step 2
```python
["back2backPercent", "+= ", "0.1e+2f", "*percent;\n"]
```

After step 3
```python
["back2backPercent", "+= ", "0.1e+2f", "*", "percent", ";", "\n"]
```

After step 4
```python
["back2backPercent", "+=", "0.1e+2f", "*", "percent", ";", "\n"]
```

Note that keywords like `abstract`, `continue`, `for` are not treated in any special way
