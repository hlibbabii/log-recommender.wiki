### 26.10.18

```shell
lorec dataset ls -l en_100_percent
```

```shell
-|------------  spl  numspl  scspl  nonewlinestabs  nocom  nostr  en_only      tokens      vocabsize
0001000         0      0         0        1          0        0     0          1300460436* 4056083*
0001001         0      0         0        1          0        0     1          1300302240* 3921255*
0001110         0      0         0        1          1        1     0          805162904*  3644132*
0001111         0      0         0        1          1        1     1          805162904*  3892414*
1001000         1      0         0        1          0        0     0          1795435295  1194202
1001001         1      0         0        1          0        0     1          1795266013  1083692
1001110         1      0         0        1          1        1     0          1196788860  657882
1001111         1      0         0        1          1        1     1          1196788860  653356
1101000         1      1         0        1          0        0     0          1833544483  682638
1101001         1      1         0        1          0        0     1          1833372030  572137
1101110         1      1         0        1          1        1     0          1218189692  260737
1101111         1      1         0        1          1        1     1          1218189692  256211
1111001         1      1         1        1          0        0     1          1870162531  416712
1111111         1      1         1        1          1        1     1          1241997210  83436
```

\* this data is calculated only for 50 percents of projects

```shell
lorec dataset ls multilang_100_percent
```

```shell
-|------------  spl  numspl  scspl  nonewlinestabs  nocom  nostr  en_only  tokens      vocabsize
1101000         1      1         0        1           0      0      0    1851882609     762365
1101001         1      1         0        1           0      0      1    1851514913     605921
```

```shell
lorec vocab oov en_100_percent
```

```shell
-|------------  vocabsize  n_tokens    >=2      >=2             >=3      >=3              >=4      >=4              >=5      >=5
0001000         4056083    1300460436  3094720  961363(0.157%)  2308417  2533969(0.415%)  1867634  3856318(0.631%)  1529976  5206950(0.852%)
0001001         3921255    1300302240  3013976  907279(0.151%)  2252371  2430489(0.406%)  1823411  3717369(0.620%)  1494435  5033273(0.840%)
0001110         3644132    805162904   2912818  731314(0.169%)  2200004  2156942(0.498%)  1770421  3445691(0.795%)  1439918  4767703(1.100%)
0001111         3892414    805162904   3113020  779394(0.164%)  2348868  2307698(0.486%)  1893068  3675098(0.774%)  1536972  5099482(1.075%)
1001000         1194202    1795435295  717612   476590(0.027%)  507730   896354(0.050%)   428264   1134752(0.063%)  364938   1388056(0.077%)
1001001         1083692    1795266013  673362   410330(0.023%)  481796   793462(0.044%)   408476   1013422(0.056%)  349271   1250242(0.070%)
1001110         657882     1196788860  435426   222456(0.019%)  321937   449434(0.038%)   277361   583162(0.049%)   240150   732006(0.061%)
1001111         653356     1196788860  431559   221797(0.019%)  318678   447559(0.037%)   274461   580210(0.048%)   237577   727746(0.061%)
1101000         682638     1833544483  459130   223508(0.012%)  348317   445134(0.024%)   298730   593895(0.032%)   255447   767027(0.042%)
1101001         572137     1833372030  414886   157251(0.009%)  322388   342247(0.019%)   278949   472564(0.026%)   239781   629236(0.034%)
1101110         260737     1218189692  234886   25851(0.002%)   199388   96847(0.008%)    175615   168166(0.014%)   154942   250858(0.021%)
1101111         256211     1218189692  231019   25192(0.002%)   196129   94972(0.008%)    172715   165214(0.014%)   152369   246598(0.020%)
1111001         416712     1870162531  265116   151596(0.008%)  188960   303908(0.016%)   159260   393008(0.021%)   132895   498468(0.027%)
1111111         83436      1241997210  74934    8502(0.001%)    65701    26968(0.002%)    59416    45823(0.004%)    54465    65627(0.005%)
```

```shell
lorec vocab oov multilang_100_percent
```

```shell
-|------------  vocabsize  n_tokens    >=2     >=2             >=3     >=3             >=4     >=4             >=5     >=5
1101000         762365     1851882609  507141  255224(0.014%)  375584  518338(0.028%)  322427  677809(0.037%)  274316  870253(0.047%)
1101001         605921     1851514913  435306  170615(0.009%)  336964  367299(0.020%)  291378  504057(0.027%)  250615  667109(0.036%)
```

### 27.11.18

Preparation
```shell
cd ~/log-recommender
cp /home/lv71161/hlibbabii/log-recommender/nn-data/new_framework/en_100_percent/metadata/101010/vocab vocab
python logrec/dataprep/split/bpe.py --reset --n-merges 1000 --base-dir ~/log-recommender/
```


```shell
lorec dataset ls -l en_100_percent
```

```shell
-|------------  enonly  nocomstr  spl  nosep  nonewlinestabs  nologs  tokens      vocabsize
000010          0       0         0    0      1               0       1386817020  7154548
000110          0       0         0    1      1               0       1386817020  7154548
001010          0       0         1    0      1               0       1870831715  1236043
001110          0       0         1    1      1               0       2139640225  1236043
002010          0       0         2    0      1               0       1947051453  784558
002110          0       0         2    1      1               0       2205290554  784558
004010          0       0         4    0      1               0       2738459032  6704
004110          0       0         4    1      1               0       2852308950  6704
010010          0       1         0    0      1               0       1299879611  6472531
010110          0       1         0    1      1               0       1299879611  6472531
011010          0       1         1    0      1               0       1744479444  989310
011110          0       1         1    1      1               0       1993860344  989311
012010          0       1         2    0      1               0       1810613256  587176
012110          0       1         2    1      1               0       2050315114  587177
014010          0       1         4    0      1               0       2537996912  5967
014110          0       1         4    1      1               0       2644310902  5967
101010          1       0         1    0      1               0       1870612874  1130395
101110          1       0         1    1      1               0       2139413140  1130395
102010          1       0         2    0      1               0       1946826236  678918
102110          1       0         2    1      1               0       2205057163  678918
104010          1       0         4    0      1               0       2720537988  1126
104110          1       0         4    1      1               0       2841022793  1126
111010          1       1         1    0      1               0       1744275618  894960
111110          1       1         1    1      1               0       1993648552  894961
112010          1       1         2    0      1               0       1810403516  492833
112110          1       1         2    1      1               0       2050097455  492834
114010          1       1         4    0      1               0       2521543652  1118
114110          1       1         4    1      1               0       2633991733  1118
```

## Log position classifiers

### 01.01.19

Training classifier from scratch. threshold - 25 %. 

negative test-cases from files without logging. fake logs are inserted in loggable blocks after { } or ;

positive test cases - one of the log-statements in a file is replaced  
```
data = Data(
    dataset=DEFAULT_DATASET,
    repr='104110',
    percent=5,
    start_from=0,
)

arch = Arch(
    bidir=False,
    bs=32,
    bptt=200,
    em_sz=150,  # size of each embedding vector
    nh=300,  # number of hidden activations per layer
    nl=3,  # number of layers
    min_freq=0,
    betas=[0.7, 0.99],
    clip=0.3,
    reg_fn=RegFn(alpha=2, beta=1),
    drop=Droupouts(outi=0.05, out=0.05, w=0.1, oute=0.02, outh=0.05),
)
lr= 1e-3
Stage(0, Cycle(len=5, n=1, mult=2))

```

```
INFO:fastai.model:epoch      trn_loss   val_loss   accuracy   mrr        
INFO:fastai.model:    0      0.204973   0.217988   0.91371    0.956855  
INFO:root:Starting validation
INFO:fastai.model:    1      0.156579   0.181444   0.925517   0.962759  
INFO:root:Starting validation
INFO:fastai.model:    2      0.161824   0.170267   0.928578   0.964289  
INFO:root:Starting validation
INFO:fastai.model:    3      0.12457    0.150822   0.937987   0.968993  
INFO:root:Starting validation
INFO:fastai.model:    4      0.109997   0.154174   0.937367   0.968683
```

Only where logs exist, only withing loggable blocks, p=0.5 for removing log statements

Only context before

### No pretraining -  (06.01.19)

5_n_0_-_baseline

```json
{"arch": {"betas": [0.7, 0.99], "bidir": false, "qrnn": false, "bptt": 200, "bs": 32, "clip": 0.3, "drop": {"out": 0.05, "oute": 0.02, "outh": 0.05, "outi": 0.05, "w": 0.1}, "em_sz": 150, "min_freq": 0, "nh": 300, "nl": 3, "reg_fn": {"alpha": 2, "beta": 1}}, "base_model": null, "training": {"lrs": [0.001, 0.001, 0.001, 0.001, 0.001], "metrics": ["accuracy", "mrr"], "stages": [{"cycle": {"len": 5, "mult": 2, "n": 1}, "freeze_to": 0}], "wds": 1e-06}}
```

Results:
```shell
INFO - 2019-01-03 10:00:26,664 :epoch      trn_loss   val_loss   accuracy   mrr        
INFO - 2019-01-03 10:00:26,670 :    0      0.537774   0.529658   0.736111   0.868056  
INFO - 2019-01-03 10:08:09,298 :Starting validation
INFO - 2019-01-03 10:09:03,409 :    1      0.489278   0.493767   0.762196   0.881098  
INFO - 2019-01-03 10:16:45,860 :Starting validation
INFO - 2019-01-03 10:17:40,997 :    2      0.482539   0.492174   0.763455   0.881727  
INFO - 2019-01-03 10:25:25,290 :Starting validation
INFO - 2019-01-03 10:26:21,259 :    3      0.429235   0.495631   0.762413   0.881207  
INFO - 2019-01-03 10:34:04,304 :Starting validation
INFO - 2019-01-03 10:35:00,050 :    4      0.429446   0.497778   0.757943   0.878971
```

### No pretraining - with different learning rates (06.01.19)

5_n_0_-_len_1_n_5

```json
{"arch": {"betas": [0.7, 0.99], "bidir": false, "qrnn": false, "bptt": 200, "bs": 32, "clip": 0.3, "drop": {"out": 0.05, "oute": 0.02, "outh": 0.05, "outi": 0.05, "w": 0.1}, "em_sz": 150, "min_freq": 0, "nh": 300, "nl": 3, "reg_fn": {"alpha": 2, "beta": 1}}, "base_model": null, "training": {"lrs": [2.1882987290360978e-05, 5.689576695493855e-05, 9.174166759556839e-05, 0.0003846153846153846, 0.001], "metrics": ["accuracy", "mrr"], "stages": [{"cycle": {"len": 1, "mult": 2, "n": 5}, "freeze_to": 0}], "wds": 1e-06}}
```

```shell
INFO - 2019-01-03 13:14:39,897 :epoch      trn_loss   val_loss   accuracy   mrr        
INFO - 2019-01-03 13:14:39,898 :    0      0.554927   0.549756   0.721571   0.860786  
INFO - 2019-01-03 13:22:24,262 :Starting validation
INFO - 2019-01-03 13:23:17,553 :    1      0.542342   0.534705   0.73954    0.86977   
INFO - 2019-01-03 13:31:03,535 :Starting validation
INFO - 2019-01-03 13:31:56,935 :    2      0.522533   0.528053   0.736675   0.868338  
INFO - 2019-01-03 13:39:45,133 :Starting validation
INFO - 2019-01-03 13:40:41,651 :    3      0.53198    0.523896   0.743837   0.871918  
INFO - 2019-01-03 13:48:28,482 :Starting validation
INFO - 2019-01-03 13:49:22,668 :    4      0.518482   0.517864   0.746832   0.873416  
INFO - 2019-01-03 13:57:09,625 :Starting validation
INFO - 2019-01-03 13:58:02,828 :    5      0.5203     0.513439   0.749306   0.874653  
INFO - 2019-01-03 14:05:50,357 :Starting validation
INFO - 2019-01-03 14:06:44,809 :    6      0.521947   0.513729   0.747092   0.873546  
INFO - 2019-01-03 14:14:31,055 :Starting validation
INFO - 2019-01-03 14:15:24,929 :    7      0.528938   0.515779   0.750087   0.875043  
INFO - 2019-01-03 14:23:09,852 :Starting validation
INFO - 2019-01-03 14:24:04,068 :    8      0.490637   0.520538   0.746701   0.873351  
INFO - 2019-01-03 14:31:48,644 :Starting validation
INFO - 2019-01-03 14:32:44,832 :    9      0.50911    0.507301   0.752821   0.876411  
INFO - 2019-01-03 14:40:29,507 :Starting validation
INFO - 2019-01-03 14:41:23,341 :    10     0.475745   0.507439   0.755208   0.877604  
INFO - 2019-01-03 14:49:07,837 :Starting validation
INFO - 2019-01-03 14:50:02,554 :    11     0.476815   0.505555   0.756424   0.878212  
INFO - 2019-01-03 14:57:47,085 :Starting validation
INFO - 2019-01-03 14:58:41,775 :    12     0.471486   0.503953   0.755642   0.877821  
INFO - 2019-01-03 15:06:25,447 :Starting validation
INFO - 2019-01-03 15:07:20,335 :    13     0.476168   0.502645   0.75638    0.87819   
INFO - 2019-01-03 15:15:05,766 :Starting validation
INFO - 2019-01-03 15:16:00,890 :    14     0.482013   0.503152   0.756076   0.878038  
INFO - 2019-01-03 15:23:44,594 :Starting validation
INFO - 2019-01-03 15:24:39,073 :    15     0.512477   0.504781   0.754123   0.877062  
INFO - 2019-01-03 15:32:19,376 :Starting validation
INFO - 2019-01-03 15:33:13,875 :    16     0.498393   0.508591   0.75447    0.877235  
INFO - 2019-01-03 15:40:56,589 :Starting validation
INFO - 2019-01-03 15:41:51,110 :    17     0.495111   0.512267   0.74592    0.87296   
INFO - 2019-01-03 15:49:17,346 :Starting validation
INFO - 2019-01-03 15:50:11,907 :    18     0.480763   0.504235   0.75612    0.87806   
INFO - 2019-01-03 15:57:42,238 :Starting validation
INFO - 2019-01-03 15:58:38,053 :    19     0.48234    0.504655   0.757378   0.878689  
INFO - 2019-01-03 16:06:06,867 :Starting validation
INFO - 2019-01-03 16:06:59,968 :    20     0.483298   0.502674   0.755295   0.877648  
INFO - 2019-01-03 16:14:28,636 :Starting validation
INFO - 2019-01-03 16:15:23,173 :    21     0.471768   0.501134   0.758854   0.879427  
INFO - 2019-01-03 16:22:48,173 :Starting validation
INFO - 2019-01-03 16:23:43,018 :    22     0.455789   0.505893   0.7602     0.8801    
INFO - 2019-01-03 16:31:29,459 :Starting validation
INFO - 2019-01-03 16:32:23,937 :    23     0.460586   0.504777   0.756858   0.878429  
INFO - 2019-01-03 16:40:10,634 :Starting validation
INFO - 2019-01-03 16:41:04,503 :    24     0.456136   0.504373   0.757378   0.878689  
INFO - 2019-01-03 16:48:49,360 :Starting validation
INFO - 2019-01-03 16:49:44,535 :    25     0.441136   0.508775   0.758203   0.879102  
INFO - 2019-01-03 16:57:23,217 :Starting validation
INFO - 2019-01-03 16:58:17,612 :    26     0.460307   0.506466   0.757205   0.878602  
INFO - 2019-01-03 17:06:01,351 :Starting validation
INFO - 2019-01-03 17:06:55,855 :    27     0.444729   0.508005   0.759115   0.879557  
INFO - 2019-01-03 17:14:42,320 :Starting validation
INFO - 2019-01-03 17:15:37,802 :    28     0.450901   0.50934    0.760807   0.880404  
INFO - 2019-01-03 17:23:21,782 :Starting validation
INFO - 2019-01-03 17:24:17,008 :    29     0.440859   0.504941   0.759549   0.879774  
INFO - 2019-01-03 17:32:00,927 :Starting validation
INFO - 2019-01-03 17:32:56,135 :    30     0.445944   0.504682   0.758811   0.879405
```
### No pretraining -  (06.01.19)

5_n_0_-_len_1_n_5_

```json
{"arch": {"betas": [0.7, 0.99], "bidir": false, "qrnn": false, "bptt": 200, "bs": 32, "clip": 0.3, "drop": {"out": 0.05, "oute": 0.02, "outh": 0.05, "outi": 0.05, "w": 0.1}, "em_sz": 150, "min_freq": 0, "nh": 300, "nl": 3, "reg_fn": {"alpha": 2, "beta": 1}}, "base_model": null, "training": {"lrs": [0.001, 0.001, 0.001, 0.001, 0.001], "metrics": ["accuracy", "mrr"], "stages": [{"cycle": {"len": 1, "mult": 2, "n": 5}, "freeze_to": 0}], "wds": 1e-06}}
```

```shell
INFO - 2019-01-03 13:21:59,478 :epoch      trn_loss   val_loss   accuracy   mrr        
INFO - 2019-01-03 13:21:59,479 :    0      0.52193    0.51288    0.751302   0.875651  
INFO - 2019-01-03 13:29:49,623 :Starting validation
INFO - 2019-01-03 13:30:38,738 :    1      0.498501   0.503829   0.753299   0.876649  
INFO - 2019-01-03 13:38:30,448 :Starting validation
INFO - 2019-01-03 13:39:21,157 :    2      0.46294    0.493781   0.76059    0.880295  
INFO - 2019-01-03 13:47:10,316 :Starting validation
INFO - 2019-01-03 13:48:00,945 :    3      0.496913   0.510962   0.750043   0.875022  
INFO - 2019-01-03 13:55:50,134 :Starting validation
INFO - 2019-01-03 13:56:40,737 :    4      0.472436   0.492369   0.761155   0.880577  
INFO - 2019-01-03 14:04:17,032 :Starting validation
INFO - 2019-01-03 14:05:06,980 :    5      0.437644   0.492974   0.76237    0.881185  
INFO - 2019-01-03 14:12:54,603 :Starting validation
INFO - 2019-01-03 14:13:45,125 :    6      0.420573   0.499126   0.761589   0.880794  
INFO - 2019-01-03 14:21:29,546 :Starting validation
INFO - 2019-01-03 14:22:19,987 :    7      0.463624   0.493115   0.760981   0.88049   
INFO - 2019-01-03 14:30:09,013 :Starting validation
INFO - 2019-01-03 14:30:59,310 :    8      0.433874   0.501464   0.762717   0.881359  
INFO - 2019-01-03 14:38:49,648 :Starting validation
INFO - 2019-01-03 14:39:40,790 :    9      0.412629   0.506352   0.759201   0.879601  
INFO - 2019-01-03 14:47:30,907 :Starting validation
INFO - 2019-01-03 14:48:21,877 :    10     0.404018   0.517407   0.753212   0.876606  
INFO - 2019-01-03 14:56:11,693 :Starting validation
INFO - 2019-01-03 14:57:02,473 :    11     0.361885   0.542444   0.749523   0.874761  
INFO - 2019-01-03 15:04:50,420 :Starting validation
INFO - 2019-01-03 15:05:40,297 :    12     0.345951   0.575808   0.748655   0.874327  
INFO - 2019-01-03 15:13:28,144 :Starting validation
INFO - 2019-01-03 15:14:17,947 :    13     0.314838   0.59929    0.746788   0.873394  
INFO - 2019-01-03 15:22:06,481 :Starting validation
INFO - 2019-01-03 15:22:56,254 :    14     0.31189    0.609771   0.749566   0.874783  
INFO - 2019-01-03 15:30:50,585 :Starting validation
INFO - 2019-01-03 15:31:39,964 :    15     0.389288   0.536143   0.75842    0.87921
INFO - 2019-01-03 15:39:27,583 :Starting validation
INFO - 2019-01-03 15:40:19,009 :    16     0.387752   0.542646   0.755469   0.877734  
INFO - 2019-01-03 15:48:06,025 :Starting validation
INFO - 2019-01-03 15:48:55,751 :    17     0.34102    0.580248   0.750608   0.875304  
INFO - 2019-01-03 15:56:46,731 :Starting validation
INFO - 2019-01-03 15:57:36,604 :    18     0.33718    0.608867   0.745443   0.872721  
INFO - 2019-01-03 16:05:21,877 :Starting validation
INFO - 2019-01-03 16:06:11,365 :    19     0.316898   0.620139   0.743663   0.871832  
INFO - 2019-01-03 16:14:01,550 :Starting validation
INFO - 2019-01-03 16:14:51,828 :    20     0.282705   0.661587   0.745009   0.872504  
INFO - 2019-01-03 16:22:28,261 :Starting validation
INFO - 2019-01-03 16:23:18,473 :    21     0.247495   0.742232   0.74553    0.872765  
INFO - 2019-01-03 16:31:04,093 :Starting validation
INFO - 2019-01-03 16:31:54,213 :    22     0.198121   0.808204   0.744271   0.872135  
INFO - 2019-01-03 16:39:47,903 :Starting validation
INFO - 2019-01-03 16:40:37,792 :    23     0.189731   0.881107   0.740365   0.870182  
INFO - 2019-01-03 16:48:26,316 :Starting validation
INFO - 2019-01-03 16:49:16,288 :    24     0.165354   0.92795    0.738715   0.869358  
INFO - 2019-01-03 16:57:06,016 :Starting validation
INFO - 2019-01-03 16:57:55,722 :    25     0.145111   1.004503   0.742448   0.871224  
INFO - 2019-01-03 17:05:44,255 :Starting validation
INFO - 2019-01-03 17:06:33,914 :    26     0.107278   1.032536   0.738411   0.869206  
INFO - 2019-01-03 17:14:25,064 :Starting validation
INFO - 2019-01-03 17:15:16,559 :    27     0.097949   1.063329   0.742274   0.871137  
INFO - 2019-01-03 17:23:01,894 :Starting validation
INFO - 2019-01-03 17:23:53,331 :    28     0.094118   1.107477   0.738932   0.869466  
INFO - 2019-01-03 17:31:41,600 :Starting validation
INFO - 2019-01-03 17:32:31,483 :    29     0.083741   1.114846   0.73776    0.86888   
INFO - 2019-01-03 17:40:20,682 :Starting validation
INFO - 2019-01-03 17:41:10,202 :    30     0.07488    1.121577   0.73546    0.86773
```
Context before and after

### No pretraining -  (06.01.19)

5_n_0_-_n_4

```json
{"arch": {"betas": [0.7, 0.99], "bidir": false, "bptt": 200, "bs": 32, "clip": 0.3, "drop": {"out": 0.05, "oute": 0.02, "outh": 0.05, "outi": 0.05, "w": 0.1}, "em_sz": 150, "min_freq": 0, "nh": 300, "nl": 3, "qrnn": false, "reg_fn": {"alpha": 2, "beta": 1}}, "base_model": null, "training": {"lrs": [0.001, 0.001, 0.001, 0.001, 0.001], "metrics": ["accuracy", "mrr"], "stages": [{"cycle": {"len": 1, "mult": 2, "n": 4}, "freeze_to": 0}], "wds": 1e-06}}
```

```shell
INFO - 2019-01-05 13:45:54,736 :epoch      trn_loss   val_loss   accuracy   mrr        
INFO - 2019-01-05 13:45:54,737 :    0      0.510561   0.50467    0.752821   0.876411  
INFO - 2019-01-05 14:05:19,557 :Starting validation
INFO - 2019-01-05 14:07:29,823 :    1      0.482449   0.488015   0.755512   0.877756  
INFO - 2019-01-05 14:26:51,972 :Starting validation
INFO - 2019-01-05 14:29:02,159 :    2      0.443084   0.470247   0.774306   0.887153  
INFO - 2019-01-05 14:48:22,825 :Starting validation
INFO - 2019-01-05 14:50:33,161 :    3      0.461404   0.487453   0.771571   0.885786  
INFO - 2019-01-05 15:09:50,380 :Starting validation
INFO - 2019-01-05 15:12:00,433 :    4      0.437893   0.470081   0.771094   0.885547  
INFO - 2019-01-05 15:31:14,045 :Starting validation
INFO - 2019-01-05 15:33:23,988 :    5      0.398901   0.478162   0.775      0.8875    
INFO - 2019-01-05 15:52:38,005 :Starting validation
INFO - 2019-01-05 15:54:47,927 :    6      0.351557   0.488613   0.775825   0.887912  
INFO - 2019-01-05 16:14:01,924 :Starting validation
INFO - 2019-01-05 16:16:11,930 :    7      0.441549   0.487691   0.769227   0.884614  
INFO - 2019-01-05 16:35:25,598 :Starting validation
INFO - 2019-01-05 16:37:35,417 :    8      0.398265   0.483992   0.775521   0.88776   
INFO - 2019-01-05 16:56:49,315 :Starting validation
INFO - 2019-01-05 16:58:59,187 :    9      0.371073   0.496516   0.766016   0.883008  
INFO - 2019-01-05 17:18:12,358 :Starting validation
INFO - 2019-01-05 17:20:22,217 :    10     0.345977   0.523517   0.767578   0.883789  
INFO - 2019-01-05 17:39:36,096 :Starting validation
INFO - 2019-01-05 17:41:45,912 :    11     0.286964   0.556108   0.769444   0.884722  
INFO - 2019-01-05 18:00:59,586 :Starting validation
INFO - 2019-01-05 18:03:09,540 :    12     0.28013    0.60005    0.766667   0.883333  
INFO - 2019-01-05 18:22:23,342 :Starting validation
INFO - 2019-01-05 18:24:33,218 :    13     0.242755   0.640092   0.762717   0.881359  
INFO - 2019-01-05 18:43:48,818 :Starting validation
INFO - 2019-01-05 18:45:58,684 :    14     0.214163   0.652491   0.760807   0.880404
```

### No pretraining - bptt = 500 (06.01.19)

5_n_0_-_bptt_500_n_2

```json
{"arch": {"betas": [0.7, 0.99], "bidir": false, "bptt": 500, "bs": 32, "clip": 0.3, "drop": {"out": 0.05, "oute": 0.02, "outh": 0.05, "outi": 0.05, "w": 0.1}, "em_sz": 150, "min_freq": 0, "nh": 300, "nl": 3, "qrnn": false, "reg_fn": {"alpha": 2, "beta": 1}}, "base_model": null, "training": {"lrs": [0.001, 0.001, 0.001, 0.001, 0.001], "metrics": ["accuracy", "mrr"], "stages": [{"cycle": {"len": 1, "mult": 2, "n": 2}, "freeze_to": 0}], "wds": 1e-06}}
```

```shell
INFO - 2019-01-05 21:35:56,692 :    0      0.502191   0.506256   0.752474   0.876237  
INFO - 2019-01-05 21:48:27,875 :Starting validation
INFO - 2019-01-05 21:50:54,812 :    1      0.50197    0.486198   0.761198   0.880599  
INFO - 2019-01-05 22:03:21,423 :Starting validation
INFO - 2019-01-05 22:05:48,382 :    2      0.43959    0.474564   0.769097   0.884549
```

### No pretraining - bptt = 500, larger dropouts (06.01.19)

5_n_0_-_outi_0.2_w_0.25_oute_0.2_outh_0.2_out_0.2

```json
{"arch": {"betas": [0.7, 0.99], "bidir": false, "bptt": 500, "bs": 32, "clip": 0.3, "drop": {"out": 0.2, "oute": 0.2, "outh": 0.2, "outi": 0.2, "w": 0.25}, "em_sz": 150, "min_freq": 0, "nh": 300, "nl": 3, "qrnn": false, "reg_fn": {"alpha": 2, "beta": 1}}, "base_model": null, "training": {"lrs": [0.001, 0.001, 0.001, 0.001, 0.001], "metrics": ["accuracy", "mrr"], "stages": [{"cycle": {"len": 1, "mult": 2, "n": 2}, "freeze_to": 0}], "wds": 1e-06}}
```

```shell
INFO - 2019-01-05 22:12:37,522 :epoch      trn_loss   val_loss   accuracy   mrr        
INFO - 2019-01-05 22:12:37,522 :    0      0.567481   0.533422   0.732682   0.866341  
INFO - 2019-01-05 22:25:18,109 :Starting validation
INFO - 2019-01-05 22:27:41,626 :    1      0.553849   0.522635   0.741667   0.870833  
INFO - 2019-01-05 22:40:17,839 :Starting validation
INFO - 2019-01-05 22:42:41,558 :    2      0.510744   0.492721   0.754818   0.877409
```

### No pretraining - bptt = 500, larger dropouts, nhidden = 750 (06.01.19)

5_n_0_-_nh_750
5_n_0_-_nh_750_extratrained
5_n_0_-_nh_750_extratrained_extratrained

```json
{"arch": {"betas": [0.7, 0.99], "bidir": false, "bptt": 500, "bs": 32, "clip": 0.3, "drop": {"out": 0.2, "oute": 0.2, "outh": 0.2, "outi": 0.2, "w": 0.25}, "em_sz": 150, "min_freq": 0, "nh": 750, "nl": 3, "qrnn": false, "reg_fn": {"alpha": 2, "beta": 1}}, "base_model": null, "training": {"lrs": [0.001, 0.001, 0.001, 0.001, 0.001], "metrics": ["accuracy", "mrr"], "stages": [{"cycle": {"len": 1, "mult": 2, "n": 2}, "freeze_to": 0}], "wds": 1e-06}}
```

```shell
INFO - 2019-01-06 00:53:32,268 :epoch      trn_loss   val_loss   accuracy   mrr        
INFO - 2019-01-06 00:53:32,269 :    0      0.552188   0.523824   0.736719   0.868359  
INFO - 2019-01-06 01:22:02,748 :Starting validation
INFO - 2019-01-06 01:27:38,453 :    1      0.5279     0.504561   0.751302   0.875651  
INFO - 2019-01-06 01:56:05,482 :Starting validation
INFO - 2019-01-06 02:01:41,153 :    2      0.499083   0.495726   0.75408    0.87704

INFO - 2019-01-06 14:56:49,984 :    0      0.518929   0.497277   0.753602   0.876801  
INFO - 2019-01-06 15:25:19,317 :Starting validation
INFO - 2019-01-06 15:30:53,433 :    1      0.499387   0.483523   0.763976   0.881988  
INFO - 2019-01-06 15:59:19,096 :Starting validation
INFO - 2019-01-06 16:04:53,156 :    2      0.461588   0.475173   0.769878   0.884939  
INFO - 2019-01-06 16:33:19,230 :Starting validation
INFO - 2019-01-06 16:38:52,836 :    3      0.470303   0.474315   0.769705   0.884852

INFO - 2019-01-06 17:21:48,811 :    0      0.483667   0.489862   0.753906   0.876953  
INFO - 2019-01-06 17:50:26,381 :Starting validation
INFO - 2019-01-06 17:56:03,077 :    1      0.490451   0.47777    0.771007   0.885503  
INFO - 2019-01-06 18:24:37,229 :Starting validation
INFO - 2019-01-06 18:30:13,694 :    2      0.476251   0.473247   0.773872   0.886936  
INFO - 2019-01-06 18:58:47,165 :Starting validation
INFO - 2019-01-06 19:04:23,345 :    3      0.442393   0.475933   0.773698   0.886849  
INFO - 2019-01-06 19:32:55,447 :Starting validation
INFO - 2019-01-06 19:38:31,811 :    4      0.43697    0.471946   0.777387   0.888694  
INFO - 2019-01-06 20:07:03,458 :Starting validation
INFO - 2019-01-06 20:12:39,654 :    5      0.432561   0.473649   0.77717    0.888585  
INFO - 2019-01-06 20:41:13,470 :Starting validation
INFO - 2019-01-06 20:46:49,762 :    6      0.397827   0.480537   0.777431   0.888715  
INFO - 2019-01-06 21:15:21,394 :Starting validation
INFO - 2019-01-06 21:20:57,566 :    7      0.386497   0.482225   0.776953   0.888477
```


#### Examples
```java
617x<pad> package jrds.standalone;
import java.io.File;
import java.util.Properties;
import jrds.HostsList;
import jrds.PropertiesManager;
import jrds.StoreOpener;
import jrds.starter.Timer;
import org.apache.log4J.Logger;

/* * * @ author `e Bacchella **/
public class Collector extends CommandStarterImpl{
    static final private Logger logger = Logger.getLogger ( Collector.class );
    String propFile = " jrds.properties ";

    public void configure ( Properties configuration ){
        <log_statement> 
        propFile = configuration.getProperty ( " propertiesFile " , propFile );
    }

    public void start ( String [ ] args ) throws Exception{
        PropertiesManager pm = new PropertiesManager ( new File ( propFile ) );
        jrds.JrdsLoggerConfiguration.configure ( pm );
        System.getProperties ( ).setProperty ( " java.awt.headless " , " true " );
        System.getProperties ( ).putAll ( pm );
        StoreOpener.prepare ( pm.rrdbackend , pm.dbPoolSize );
        HostsList hl = new HostsList ( pm );

        ?????????????????????

        for ( Timer t : hl.getTimers ( ) ){
            t.collectAll ( );
        }
        StoreOpener.stop ( );
    }
}
953x<pad>
```
0: [0.82391]
1: [0.17609]
Actual label: 1

```java
784x<pad> package org.hyperion;
import java.util.logging.Level;
import java.util.logging.Logger;
import org.hyperion.<non_eng>.FileServer;
import org.hyperion.rs2.RS2Server;
import org.hyperion.rs2.model.World;
/* * * A class to start both the file and game servers.* @ author Graham Edgecombe **/
public class Server{
    /* * * The protocol version.*/
    public static final int VERSION = 317;
    /* * * Logger instance.*/
    private static final Logger logger = Logger.getLogger ( Server.class.getName ( ) );
    /* * * The entry point of the application.* @ param args The command line arguments.*/
    public static void main ( String [ ] args ){


        <log_statement> 
        World.getWorld ( );
        // this starts off background loading 
        try{
            new FileServer ( ).bind ( ).start ( );
            new RS2Server ( ).bind ( RS2Server.PORT ).start ( );
        } catch ( Exception ex ){
            logger.log ( Level.SEVERE , " Error starting Hyperion." , ex );
            System.exit ( 1 );
        }
    }
}
 886x<pad>
```

0: [0.94024]
1: [0.05976]
Actual label: 0

```java
621x<pad> /* * Copyright 2010 Hjortur Stefan Olafsson * * Licensed under the Apache License , Version 2.0 ( the " License " );
* you may not use this file except in compliance with the License.* You may obtain a copy of the License at * * http : // www.apache.org / licenses / 
LICENSE - 2.0 * * Unless required by applicable law or agreed to in writing , software * distributed under the License is distributed on an " AS IS " 
BASIS , * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND , either express or implied.* See the License for the specific language governing permissions a
nd * limitations under the License.**/
package twigkit.klustr.strategy;
import org.slf4J.Logger;
import org.slf4J.LoggerFactory;
import twigkit.klustr.ResourcesModificationException;
/* * * Select resource from cluster by round - robin.**/
public class RoundRobin < T > implements Strategy < T >{
    private static final Logger logger = LoggerFactory.getLogger ( RoundRobin.class );
    private T [ ] resources;
    private int resourceToUse;
    public void setResources ( T...resources ) throws ResourcesModificationException{
        this.resources = resources;
    }
    public T next ( ){
        if ( resourceToUse >= resources.length ){

            ????????????????????????????

            resourceToUse = 0;
        }
        T resource = resources [ resourceToUse ++ ];
        if ( logger.isDebugEnabled ( ) ){
        }
        return resource;
    }

    public void reset ( ){
        resourceToUse = 0;
    }
}
 934x<pad>
```

0: [0.96562]
1: [0.03438]
Actual label: 0

```java
840x<pad> package com.util.tools;
import org.apache.log4J.Logger;
import org.apache.log4J.PropertyConfigurator;

public class Log{
    private static Logger logger = Logger.getLogger ( Log.class );
    static{
        PropertyConfigurator.configure ( "./ config / log4J.properties " );
    }
    public static void debug ( String debugInfo ){
        <log_statement>
    }
    public static void info ( String Info ){
        <log_statement>
    }
    public static void error ( String errInfo ){
        <log_statement>
    }
    public static void main ( String argsp [ ] ){

        ???????????????????????

        <log_statement>}
    }
 996x<pad>
```

0: [0.9358]
1: [0.0642]
Actual label: 1

