The post-harvest processor is a series of steps in a broader data mobilization workflow employed by VertNet. Following is the full scope of the workflow, with the post-processor steps highlighted in bold.
* Pre-publication data preparation with VertNet toolkit ("migrator"): https://github.com/VertNet/toolkit/wiki
* Publish to IPT: [reference needed] or https://github.com/gbif/ipt/wiki/IPT2ManualNotes.wiki
* Update data set metadata in VertNet CartoDB resource and resource_staging tables
* Harvest to Google Cloud Storage with gulo: https://github.com/VertNet/gulo/wiki/Harvest-Workflow
* Update harvestfolder field in VertNet CartoDB resource_staging table
* Export resource_staging.csv from CartoDB
* Run check_harvest_folders.py for data sets in resource_staging.csv
* Run harvest_resource_processor.py to process data sets in resource_staging.csv
* Check processed files in a GCS directory tree for duplicates and counts
* Index: 
* Load files from processed folders into BigQuery for data sets of interest specified by GCS directory
* Create Taxon Subset snapshots: 

# Harvest First
Indexing begins with data harvested (https://github.com/VertNet/gulo/wiki/Harvest-Workflow) to Google Cloud Storage at:

https://cloud.google.com/console/project/apps~vertnet-portal/storage/vertnet-harvesting/data/ 

The harvester automatically makes a folder named for the date the harvest was begun, such as:

https://cloud.google.com/console/project/apps~vertnet-portal/storage/vertnet-harvesting/data/2014-02-06/

Folders are made for each harvested resource using a concatenation of the resource short name from the IPT and a UUID generated during harvest, to create a folder of the form:

https://cloud.google.com/console/project/apps~vertnet-portal/storage/vertnet-harvesting/data/2014-02-06/uta_herps-ab66591b-c17a-47b7-86e7-a6843e602c9b/

Within the folder for the resource are one or more files that have been split into 10000 or less records and prepared for indexing from the original Darwin Core Archive. These files have the usual names from a split command (aa, ab, ac, etc.).

# Then Index
Indexing is in its own code repository at the following URL:

https://github.com/VertNet/dwc-indexer

Make sure the code you are deploying is up to date.

```bash
git checkout master
git pull
git checkout -b feature/newfeature
```

Remove the storage folder and all its contents. This is for local deployment and testing only and should not be deployed to App Engine.

When you make changes, update the indexer_version global variable in indexer.py. This is a convenience to understand what is happened in the App Engine logs.

On 2016-07-22, the indexer was converted to a module using the gcloud tools for deployment in the branch traiter-atoms-microservice (commit ba170b49bf28813a5d23c62d7064f8470c0cf0e1). To deploy the the dev version of the indexer, run the following after setting the configuration for the module in dwc-indexer.yaml:
```
gcloud app deploy dwc-indexer.yaml --version dev --no-promote
```
