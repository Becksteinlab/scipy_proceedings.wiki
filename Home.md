# Building the paper locally

If you have rest2latex installed, put the following script at the top level as ` make_paper_locally.sh` and run it as 
```bash
 ./make_paper_locally.sh
```
Do _not check in the script_ – it should not show up in a PR!

If LaTeX complains, try wiping the output directory
```bash
rm -rf papers/shujie_fan
```

In order to build the references, run the script multiple times.
```bash
 ./make_paper_locally.sh
 ./make_paper_locally.sh
```

## ` make_paper_locally.sh`
This script assumes that the `open` command (found in macOS) can just open a PDF file. Replace with whatever you need.


```bash
#!/bin/bash

DIR=${1:-papers/shujie_fan}

if [[ ! -d $DIR ]]; then
  echo "Usage: make_paper.sh source_dir"
  exit -1
fi

NAME=$(basename $DIR)

python publisher/build_paper.py $DIR
if [ "$?" -ne "0" ]; then
    echo "Error building paper $DIR. Aborting."
    exit 1
fi

#cd $OUTDIR
#$TEX2PDF > /dev/null && $TEX2PDF | (python $WD/publisher/page_count.py)

PDF=output/${NAME}/paper.pdf
echo ">> preview $PDF"
open $PDF
```
