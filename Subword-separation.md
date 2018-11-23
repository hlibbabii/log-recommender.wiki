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
0.|3|4|5|e+|4
```
0. <sc_sep> 3 <sc_sep> 4 <sc_sep> 5 <sc_sep> e+ <sc_sep> 4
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
N_PLAY|ER|S_NUM
```
n <us_sep> play <sc_sep> er <sc_sep> s <us_sep> num 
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
0.|3|4|5|e+|4
```
<s> 0. 3 4 5 e+ 4 </s>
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
N_PLAY|ER|S_NUM
```
<s> n <us_sep> play er s <us_sep> num </s>
``