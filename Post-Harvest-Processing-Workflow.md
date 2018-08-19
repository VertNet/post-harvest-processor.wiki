The post-harvest processor is a series of steps in a broader data mobilization workflow employed by VertNet (see https://github.com/VertNet/toolkit/wiki/Mobilization-Steps). Following are the steps in that workflow, with the post-processor steps highlighted in bold.

* Pre-publication data preparation with VertNet toolkit ("migrator"): https://github.com/VertNet/toolkit/wiki
* Publish to IPT: [reference needed] or https://github.com/gbif/ipt/wiki/IPT2ManualNotes.wiki
* Update data set metadata in VertNet Carto resource_staging table. When complete, use the SQL window to execute
```
DELETE from resource
```
, then 
```
INSERT INTO resource
(
cartodb_id, title, url, created_at, updated_at, the_geom, eml, dwca, pubdate, orgname, description, emlrights, contact, email, icode, ipt, count, citation, networks, collectioncount, orgcountry, orgstateprovince, orgcity, source_url, migrator, license, lastindexed, gbifdatasetid, gbifpublisherid, doi) 
SELECT 
cartodb_id, title, url, created_at, updated_at, the_geom, eml, dwca, pubdate, orgname, description, emlrights, contact, email, icode, ipt, count::integer, citation, networks, collectioncount, orgcountry, orgstateprovince, orgcity, source_url, migrator, license, lastindexed, gbifdatasetid, gbifpublisherid, doi 
from resource_staging 
where ipt=True and networks like '%Vert%' 
```
* Harvest to Google Cloud Storage with gulo: https://github.com/VertNet/gulo/wiki/Harvest-Workflow
* **Update harvestfolder field in VertNet Carto resource_staging table**
* **Export resource_staging.csv from Carto** (for resources harvested), to the folder post-harvest-processor/lib/data, replacing the existing copy of the file. Use, for example: 

```
SELECT icode,gbifdatasetid,harvestfolder 
FROM resource_staging
WHERE 
lastindexed='2017-01-23'
ORDER BY icode, gbifdatasetid ASC
```
* **Run check_harvest_folder_GCS.py for data sets in resource_staging.csv**

```
python check_harvest_folder_GCS.py
```
If the environment does not encounter the necessary libraries, use a virtual environment with characteristics shown below.

See https://cloud.google.com/python/setup#installing_and_using_virtualenv<br>
See https://cloud.google.com/python/setup<br>
See https://virtualenv.pypa.io/en/stable/userguide/<br>

If the environment has already been built, it can be activated from the ./lib folder with:<br> 
```
source env/bin/activate
```

Otherwise, build it and activate it in order to run check_harvest_folder_GCS.py. See https://stackoverflow.com/questions/4757178/how-do-you-set-your-pythonpath-in-an-already-created-virtualenv for how to invoke a distinct PYTHONPATH from activate and to restore the pre-env PYTHONPATH in deactivate.

Then, in ./lib...<br>
```
pip2 install --upgrade virtualenv
virtualenv --python python2.7 env
source env/bin/activate
pip install --upgrade google-cloud-bigquery
pip install httplib2
pip install apiclient
pip install --upgrade google-api-python-client
pip install arrow
pip install unidecode
```

For harvest_resource_processor.py. In addition, in ./lib...
```
pip install regex
import google
print google.__path__
```

* **Remove any previous post-harvest files from the GCS directory tree 'processed' for the data source**

* **Run harvest_resource_processor.py to process data sets in resource_staging.csv**
```
python harvest_resource_processor.py
```

Turn off the environment with ```deactivate```.

* Remove data set from index (if necessary, for new occurrenceIDs or records removed): https://github.com/VertNet/dwc-indexer/wiki/Index-Workflow
* Index: https://github.com/VertNet/dwc-indexer/wiki/Index-Workflow

## Load BigQuery
* Load files from GCS directory tree 'processed' into BigQuery using bigquery_loader.py
* Check for duplication and omission following the loading process. Find data sets that have duplicates using the following pattern:
```
SELECT icode, gbifdatasetid, occurrenceid, count(*) as reps
FROM dumps.full_20171112
WHERE occurrenceid is not null
group by icode, gbifdatasetid, occurrenceid
having reps>1
```
and remove any sets that have duplicates using the pattern:
```
DELETE
FROM dumps.full_20171112
WHERE gbifdatasetid='[]'
```
Check for data sets using the pattern:
```
SELECT icode, gbifdatasetid, count(*) as reps
FROM dumps.full_20171112
group by icode, gbifdatasetid
order by icode, gbifdatasetid ASC
```

Reload only missing data sets with bigquery_loader.py until the set is complete.

* Remove any resources that should not be in the BigQuery snapshot by removing that resource from the GCS directory tree 'processed'.

* Create Taxon Subset snapshots: https://github.com/VertNet/post-harvest-processor/wiki/Making-Snapshots
