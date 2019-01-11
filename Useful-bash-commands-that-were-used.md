#### finding most logged projects

```shell
ls nn-data/new_framework/en_100_percent/classification/location/10411/train/*.label | xargs -I{}  bash -c "printf \"{} \"; grep "^1$" {} | wc -l " | sort -n -k 2
```

##### Sample output
```shell
nn-data/new_framework/en_100_percent/classification/location/10411/train/346_wonder.label 242
nn-data/new_framework/en_100_percent/classification/location/10411/train/802_geotools.label 272
nn-data/new_framework/en_100_percent/classification/location/10411/train/306_jdownloader.label 279
nn-data/new_framework/en_100_percent/classification/location/10411/train/186_mule-esb.label 302
nn-data/new_framework/en_100_percent/classification/location/10411/train/192_CONNECT.label 323
nn-data/new_framework/en_100_percent/classification/location/10411/train/531_navajo.label 402
nn-data/new_framework/en_100_percent/classification/location/10411/train/735_hadoop-common.label 492
nn-data/new_framework/en_100_percent/classification/location/10411/train/636_camel.label 517
nn-data/new_framework/en_100_percent/classification/location/10411/train/640_openflexo.label 661
```