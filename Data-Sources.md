Each Node Shape can be associated with any number of data sources.  A data source is a system from which you may obtain records that conform to the given Shape.

When describing a Shape in a spreadsheet, you may declare the associated data source(s), as shown in the screenshot below.

![Data Sources in a Spreadsheet](https://raw.githubusercontent.com/wiki/konigio/konig/images/datasource-sheet.png)

The following keywords are allows in the `Data Source` column:

| Keyword | Description |
|---------|-------------|
| AwsAurora | An Amazon Aurora Table |
| BigQueryCsvBucket | A BigQuery table backed by a Cloud Storage Bucket that holds CSV files |
| BigQueryCurrentState | A BigQuery View that implements the Current State design pattern |
| BigQueryTable | A BigQuery table |
| BigQueryView | A BigQuery view |
| GoogleCloudSqlTable | A Google Cloud SQL Table |
| GooglePubSub | A Google PubSub Topic |
|  S3Bucket | An Amazon S3 Bucket |

Each of these keywords is associated with a template that builds the association between the shape and the declared data source(s).

You can find the templates in the [WorkbookLoader](https://github.com/konigio/konig/tree/master/konig-spreadsheet/src/main/resources/WorkbookLoader) folder.

For example, here's the BigQueryTable template:
```
@prefix konig: <http://www.konig.io/ns/core/> .
@prefix gcp:   <http://www.konig.io/ns/gcp/> .

<https://www.googleapis.com/bigquery/v2/projects/${gcpProjectId}/datasets/${gcpDatasetId}/tables/${bigQueryTableId}>
	a konig:GoogleBigQueryTable, konig:DataSource;
	gcp:tableReference [
		gcp:projectId "${gcpProjectId}" ;
		gcp:datasetId "${gcpDatasetId}" ;
		gcp:tableId   "${bigQueryTableId}" 
	]
.

<${shapeId}> konig:shapeDataSource <https://www.googleapis.com/bigquery/v2/projects/${gcpProjectId}/datasets/${gcpDatasetId}/tables/${bigQueryTableId}>
.
	
```

Default values for the template parameter are defined in the [settings.properties](https://github.com/konigio/konig/blob/master/konig-spreadsheet/src/main/resources/WorkbookLoader/settings.properties) file.

For instance, by default, we have

```
bigQueryTableId: ${classLocalName}
```

This means that by default, a BigQuery table will have the same name as the local name of the target OWL class.

You can override the default values for template parameters by specifying them in the spreadsheet as shown below.


![Data Sources in a Spreadsheet](https://raw.githubusercontent.com/wiki/konigio/konig/images/datasource-param.png)

Notice that parameter values must be quoted.  You can supply multiple name:value pairs separated by commas.




