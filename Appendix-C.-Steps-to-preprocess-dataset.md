The dataset was downloaded using this [link](http://groups.inf.ed.ac.uk/cup/javaGithub/java_projects.tar.gz).

```shell
PATH_TO_RAW_ALLAMANIS_DATASET="$HOME/raw_datasets/allamanis"
```

Number of projects in the dataset:
```shell
ls "$PATH_TO_RAW_ALLAMANIS_DATASET/all" | wc -l
```

```
14436
```

Number of files in the dataset:
```shell
find "$PATH_TO_RAW_ALLAMANIS_DATASET/all" -name "*.java" | wc -l
```

```shell
2130311
```

```shell
 du -sh raw_datasets/allamanis/all
```

```
17G	raw_datasets/allamanis/all
```
Copying dataset
```shell
cp -r "$PATH_TO_RAW_ALLAMANIS_DATASET/all" "$PATH_TO_RAW_ALLAMANIS_DATASET/nodup_all"
```

Removing duplicated files
```shell
```
```shell
Total duplicates removed: 454772 out of 459562
```
Checking the number of files in the resulting set
```shell
find "$PATH_TO_RAW_ALLAMANIS_DATASET/nodup_all" -name "*.java" | wc -l
```
```shell
1675434 
```
Number of files removed `454877 (21.35%)`

Split the files into the training/test/valid sets
````shell
./split ~/raw_datasets/allamanis/nodup_all/ 70 15 15
```
Checking number of projects in training/test/validation sets
```shell
$PATH_TO_RAW_ALLAMANIS_DATASET/nodup_all/train/ | wc -l
```
```shell
10106
```

```shell
$PATH_TO_RAW_ALLAMANIS_DATASET/nodup_all/test/ | wc -l
```
```shell
2165
```

```shell
$PATH_TO_RAW_ALLAMANIS_DATASET/nodup_all/valid/ | wc -l
```
```shell
2165
```