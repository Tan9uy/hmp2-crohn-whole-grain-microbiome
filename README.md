# Whole-grain intake and gut microbiome change in Crohn's disease

## Description

This project asks one question of an existing public dataset. When a person with Crohn's disease (CD) has eaten whole grains more recently, do their gut bacteria change, in which direction, and by how much?

We compare each participant with themselves, using stool samples taken a few weeks apart and the dietary answer given with each sample. No link between diet and bacteria has been examined yet.
The methods are set out in advance so that the results cannot steer them.

## Get hmp2 data

If the two links still works :

```bash

# Create the data/raw directory if it doesn't exist
mkdir -p data/raw

# Define output directory
OUTPUT_DIR="data/raw"

# Download taxonomic profiles file
curl -o "${OUTPUT_DIR}/taxonomic_profiles_3.tsv.gz" \
  "https://g-227ca.190ebd.75bc.data.globus.org/ibdmdb/products/HMP2/MGX/2018-05-04/taxonomic_profiles_3.tsv.gz"

# Download metadata file
curl -o "${OUTPUT_DIR}/hmp2_metadata_2018-08-20.csv" \
  "https://g-227ca.190ebd.75bc.data.globus.org/ibdmdb/metadata/hmp2_metadata_2018-08-20.csv"

echo "Files downloaded to ${OUTPUT_DIR}/:"
ls -lh "${OUTPUT_DIR}/taxonomic_profiles_3.tsv.gz" "${OUTPUT_DIR}/hmp2_metadata_2018-08-20.csv"

```

If the links are broken, the two files can be downloaded manually and put the in the `data/raw folder`:

- [metadata file](https://ibdmdb.org/results)
- [Metatranscriptomics(](https://www.ibdmdb.org/downloads/html/products_MGX_2017-08-12.html) (product => Merged Table => taxonomic_profiles_3.tsv.gz)

## Install and run the project

```bash
# install the dependencies
pixi install

# run the main notebook
rmd = "Rscript -e \"rmarkdown::render('notebook.Rmd')\""
pixi run rmd
```
