The dataset was downloaded using this [link](http://groups.inf.ed.ac.uk/cup/javaGithub/java_projects.tar.gz).

```shell
PATH_TO_RAW_ALLAMANIS_DATASET="$HOME/raw_datasets/allamanis/all"
```

Number of projects in the dataset:
```shell
ls $PATH_TO_RAW_ALLAMANIS_DATASET | wc -l
```

```
14436
```

Number of files in the dataset:
```shell
find . -name "*.java" | wc -l
```

```shell
2130311
```