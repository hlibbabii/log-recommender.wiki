## Subword separation approaches

### Separators 

while
```
while
```
While
```
<cap> while
```
play|er|s
```
play <sc_sep> er <sc_sep> s
```
bestPlay|er|s
```
best <cc_sep> play <sc_sep> er <sc_sep> s
```
test_BestPlay|er|s
```
test <us_sep> <cap> best <cc_sep> play <sc_sep> er <sc_sep> s
```
test_BestPlay|er|s_mod|if|ied
```
test <us_sep> <cap> best <cc_sep> play <sc_sep> er <sc_sep> s <us_sep> mod <sc_sep> if <sc_sep> ied
```


### boundaries

while
```
while
```
While
```
<cap> while
```
play|er|s
```
<s> play er s </s>
```
bestPlay|er|s
```
<s> best <cc_sep> play er s </s>
```
test_BestPlay|er|s
```
<s> test <us_sep> <cap> best <cc_sep> play er s </s>
```
test_BestPlay|er|s_mod|if|ied
```
<s> test <us_sep> <cap> best <cc_sep> play er s <us_sep> mod if ied </s>
```