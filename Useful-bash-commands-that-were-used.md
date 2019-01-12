#### finding most logged projects

```shell
ls nn-data/new_framework/en_100_percent/classification/location/10411/train/*.label | xargs -I{}  bash -c "printf \"{} \"; grep "^[01]$" {} | wc -l " | sort -n -k 2
```

##### Sample output
```shell
...
nn-data/new_framework/en_100_percent/classification/location/10411/train/802_geotools.label 540
nn-data/new_framework/en_100_percent/classification/location/10411/train/306_jdownloader.label 548
nn-data/new_framework/en_100_percent/classification/location/10411/train/186_mule-esb.label 579
nn-data/new_framework/en_100_percent/classification/location/10411/train/192_CONNECT.label 587
nn-data/new_framework/en_100_percent/classification/location/10411/train/531_navajo.label 769
nn-data/new_framework/en_100_percent/classification/location/10411/train/735_hadoop-common.label 966
nn-data/new_framework/en_100_percent/classification/location/10411/train/636_camel.label 1013
nn-data/new_framework/en_100_percent/classification/location/10411/train/640_openflexo.label 1310
```

#### Split one project to train/test/valid set

Create fodlers
```shell
mkdir -p /home/lv71161/hlibbabii/raw_datasets/devanbu/data/1proj/640_openflexo/train
mkdir -p /home/lv71161/hlibbabii/raw_datasets/devanbu/data/1proj/640_openflexo/test
mkdir -p /home/lv71161/hlibbabii/raw_datasets/devanbu/data/1proj/640_openflexo/valid
cd /home/lv71161/hlibbabii/raw_datasets/devanbu/data/en_100_percent/train/640_openflexo
find . -type d | xargs -I{} mkdir -p /home/lv71161/hlibbabii/raw_datasets/devanbu/data/1proj/640_openflexo/train/{} /home/lv71161/hlibbabii/raw_datasets/devanbu/data/1proj/640_openflexo/test/{} /home/lv71161/hlibbabii/raw_datasets/devanbu/data/1proj/640_openflexo/valid/{}
```

```shell
find . -type f | sort -R | xargs -I{} cp {} /home/lv71161/hlibbabii/raw_datasets/devanbu/data/1proj/640_openflexo/{}
```