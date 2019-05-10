The Konig build tool generates Dataflow (a.k.a. Apache Beam) pipelines that implement batch ETL processes.  This document explains how to trigger a pipeline.

# Key Concepts

## Batch ETL Bucket
Each project has a project-specific Google Cloud Storage Bucket that stores inbound files for batch processing.

The bucket has a name that conforms to the following pattern:

```
  gs://{projectName}-batch-etl-{environmentName}
```

For example, if the project name is "pearson-gbi-uk" and the environment is "dev", then the bucket will be named:

```
  gs://pearson-gbi-uk-batch-etl-dev
```

## Content-Type
Each file to be processed must be assigned a content-type that describes the structure of the data in the file.  Typically, this will be a vendor-specific content-type as described in [Section 3.2](https://tools.ietf.org/html/rfc6838#section-3.2) of IETF RFC 6838.  It is not necessary for the content type to be registered with IANA.

Within the batch-etl bucket, there is a separate folder for inbound files of each content type.  Thus, we have folders with names of the form:
```
   gs://{projectName}-batch-etl-{environmentName}/inbound/{content-type}
```

In our example, suppose we have the following two content types:

- `application/vnd.pearson.ods.invoiceheader+csv`
- `application/vnd.pearson.ods.invoiceline+csv`

Then, we would have the folders:

- `gs://pearson-gbi-uk-batch-etl-dev/inbound/application/vnd.pearson.ods.invoiceheader+csv`
- `gs://pearson-gbi-uk-batch-etl-dev/inbound/application/vnd.pearson.ods.invoiceline+csv`

Clients that wish to trigger an ETL pipeline must first ensure that the inbound data files are placed into the proper folder.

# Options for triggering a Pipeline

Each ETL pipeline is deployed as a [Dataflow Template](https://cloud.google.com/dataflow/docs/guides/templates/overview).
Consequently, one may trigger a pipeline either via the Google Cloud Platform Console or the REST API.

The name of a Dataflow Template conforms to the following pattern:

```
   {target-dataset}-{target-table-name}-BatchPipeline
```

where `target-table-name` is the name of the target table to be populated by the pipeline.  For example, suppose that the target table is `gbi-uk.InvoiceHeader`.  Then the name of the Dataflow Template would be `gbi-uk-InvoiceHeader-BatchPipeline`.


When triggering a pipeline, one must supply a value for the "environment" parameter.  Typically the value will be `dev`, `test`, `staging`, or `prod`.  This parameter is necessary so that the pipeline will know which bucket to use when fetching inbound files.

## Triggering a Pipeline from the GCP Console
See [Using the GCP Console](https://cloud.google.com/dataflow/docs/guides/templates/executing-templates#using-the-gcp-console) for instructions about triggering a pipeline from the console.  

The console will present a form where you can enter the name of the environment before submitting the job.

## Triggering a Pipeline via the REST API
See [Using the REST API](https://cloud.google.com/dataflow/docs/guides/templates/executing-templates#using-the-rest-api) for instructions that explain how to trigger a pipeline via the REST API.

In a nutshell, you will need to submit an HTTP POST request to

```
https://dataflow.googleapis.com/v1b3/projects/{gcpProjectId}/templates:launch?gcsPath=gs://{batchEtlBucketName}/templates/{templateName}
```

where:
- `gcpProjectId` is the id of the Google Cloud Project
- `batchEtlBucketName` is the name of the Batch ETL Bucket
- `templateName` is the name of the Dataflow template


The entity body of the POST request must contain a JSON document with the following structure:

```
{
    "jobName": "{YOUR_JOB_NAME}",
    "parameters": {
        "environment" : "{environmentName}"
    },
    "environment": {
        "tempLocation": "gs://{batchEtlBucketName}/temp"
    }
}
```

where `YOUR_JOB_NAME` is a name you assign to the job so that you can track progress in the console.







