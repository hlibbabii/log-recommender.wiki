#### finding most logged projects

```shell
ls nn-data/new_framework/en_100_percent/classification/location/10411/train/*.label | xargs -I{}  bash -c "printf \"{} \"; grep "^1$" {} | wc -l " | sort -n -k 2
```