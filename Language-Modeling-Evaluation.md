## Language Modeling Evaluation

Basic config used:

```python
data = Data(
    dataset=DEFAULT_DATASET,
    repr='10411',
    percent=5,
    start_from=0,
    backwards=False
)
arch = Arch(
    bidir=False,
    qrnn=False,
    bs=32,
    validation_bs=16,
    bptt=990,
    em_sz=300,  # size of each embedding vector
    nh=650,  # number of hidden activations per layer
    nl=3,  # number of layers
    adam_betas=[0.7, 0.99],
    clip=0.3,
    reg_fn=RegFn(alpha=2, beta=1),
    drop=Droupouts(outi=0.05, out=0.05, w=0.1, oute=0.02, outh=0.05, multiplier=1.0),
)
lm_training = LMTraining(
    lr=1e-3,
    wds=1e-6,
    cycle=Cycle(n=1, len=10, mult=2),
    early_stop=True
)
```

## v1.0.0

### Performance depending on vocab size and amount of data used

#### 50%, 1+1+1+... epoch

vocab - 1000

```shell
1.363392 1.341136 0.69306 0.772244 (585 min)
1.291695 1.272443 0.705841 0.783122 (575 min) 
1.296533 1.241376(2.703575) 0.7116 (0.615459/0.725721) 0.788022 (558 min) 
1.254527 1.220296(2.660133) 0.715285 (0.618974/0.728752) 0.791241 (556 min)
```

vocab - 5000

```shell
1.697093 1.629089 0.675139 0.748936 (502 min)
1.598158 1.538505 0.689103 0.761471 (513 min)
1.563003 1.498226 (2.650242) 0.695971 (0.633471/0.711272) 0.76744 (518 min) 
1.549754 1.474371 (2.601645) 0.700078 (0.637921/0.715174)  0.771016 (497 min) 
```

vocab - 10000

```shell
1.782589 1.710251 0.679535 0.749608 (860 min)
1.702051 1.633586 0.69119 0.759985 (882 min)
1.662154 1.605309 (2.748765) 0.696347 (0.634982/0.706829) 0.764477 (876 min)
```

#### 5%, 10 + 10 + 10 + ... epochs

vocab - 1000

```shell
1.182491 1.544307 0.661536 0.744862  (561 min)
1.100755 1.502595 0.669636 0.752061 (543 min)
```

vocab - 5000

```shell
1.334392 1.840213 0.644918 0.722591 (492 min)
1.239305 1.789461 0.652876 0.73004 (472 min)
```

vocab - 10000

```shell
1.38626 1.902354 0.652485 0.726482 (846 min)
1.304401 1.856273 0.65997 0.733454 (850 min)
```

#### 5%, 10 + 10 + 10 + ... epochs (dropouts x3)

vocab - 1000

```shell
1.459788 1.617722 0.643857 0.730357 (546 min)
```

vocab - 5000

```shell
1.624205 1.928868 0.630872 0.70989 (477 min)
```

vocab - 10000

```shell
1.681764 1.966216 0.640596 0.716293 (842 min)
```

### Performance depending on bptt

#### 5%, 10 epoch, vocab - 1000

bptt = 990

```shell
1.182491 1.544307 0.661536 0.744862  (561 min)
```

bptt = 490

```shell
1.15113 1.50791 0.667299 0.750566 (588 min)
```

#### 5%, 10 epoch, vocab - 5000

bptt = 990

```shell
1.334392 1.840213 0.644918 0.722591 (492 min)
```

bptt = 490

```shell
1.290701 1.817617 0.651939 0.728441 (580 min)
```

bptt = 40

```shell
1.245306 1.853576 0.644256 0.722804 (358 min)
```

bptt = 20

```shell
1.3127 1.939411 0.63452 0.713939 (444 min)
```

#### 5%, 10 epoch, vocab - 10000

bptt = 990

```shell
1.38626 1.902354 0.652485 0.726482
```

bptt = 490

```shell
1.41428 1.889693 0.656356 0.730259
```

#### 50%, 1 epoch, vocab - 1000

bptt = 90 (bs = 128/64)

```shell
1.245649 1.293648 0.702022 0.779866 (360 min)
```

#### 50%, 1 epoch, vocab - 10000

bptt = 20 (bs = 128/64)

```shell
1.609603 1.782578 0.668518 0.741076 (498 min)
```

bptt = 40 (bs = 128/64)

```shell
1.529563 1.6855 0.680706 0.751924 (419 min)
```

bptt = 290 (bs = 32/16)

```shell
1.69854 1.693724 0.682062 0.752078 (584 min)
```


#### 50%, 1 epoch, vocab - 5000

bptt = 5 (bs = 128/64)

```shell
1.447693 2.102874 0.612735 0.694013 (840 min)
```

bptt = 10 (bs = 128/64)

```shell
1.739542 1.844419 0.649112 0.725699 (682 min)
```

bptt = 20 (bs = 128/64)

```shell
1.609014 1.714307 0.664629 0.74019 (451 min)
```

bptt = 40 (bs = 128/64)

```shell
1.60014 1.618455 0.676863 0.751263 (368 min)
```

bptt = 90 (bs = 128/64)

```shell
1.511032 1.554278 0.685031 0.758409 (340 min)
```

bptt = 290 (bs = 64/32)

```shell
1.558593 1.57891 0.682452 0.755955 (376 min)
```

### LM Performance depending on vocab size

### LM Performance depending on subword representation

### LM performance with and without cache

##v2.0.0

 14     1.162458   1.554695   0.706846   0.776869