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
find . -type d | xargs -I{} mkdir -p /home/lv71161/hlibbabii/raw_datasets/devanbu/data/1proj/train/640_openflexo/{} /home/lv71161/hlibbabii/raw_datasets/devanbu/data/1proj/test/640_openflexo/{} /home/lv71161/hlibbabii/raw_datasets/devanbu/data/1proj/valid/640_openflexo/{}
```

Check the total number of files in the project
```shell
find . -type f | wc -l
```

Copy files
```shell
find . -type f | sort -R > ~/openflexo.files
cat ~/openflexo.files | head -800 | xargs -I{} cp {} /home/lv71161/hlibbabii/raw_datasets/devanbu/data/1proj/test/640_openflexo/{}
cat ~/openflexo.files | head -1600 | tail -800 | xargs -I{} cp {} /home/lv71161/hlibbabii/raw_datasets/devanbu/data/1proj/valid/640_openflexo/{}
cat ~/openflexo.files | tail -4267 | xargs -I{} cp {} /home/lv71161/hlibbabii/raw_datasets/devanbu/data/1proj/train/640_openflexo/{}
rm ~/openflexo.files
echo "Done"
```