The [WorkbookToTurtleTransformer](https://github.com/konigio/konig/blob/ae9d9bf2cf5ec4127c76f0796e43dcf0bdf27902/konig-schemagen/src/main/java/io/konig/showl/WorkbookToTurtleTransformer.java) class loads the contents of a workbook into an in-memory RDF Graph, and then exports resources to a collection of Turtle (*.ttl) files.

To enhance `WorkbookToTurtleTransformer` so that it will export a new type of resource, follow the steps listed below:

1. Enrich `WorkbookToTurtleRequest` by adding a directory where the new resources will be stored.
2. Update `KonigSchemagenMojo` so it adds the given directory to the request.
3. Update the `transform` method of `WorkbookToTurtleTransformer`

The sections below give details for each step.

### 1. Enrich `WorkbookToTurtleRequest`

[WorkbookToTurtleRequest](https://github.com/konigio/konig/blob/e2d3ccf32efeda6ae0c237e8f0244521af95a429/konig-schemagen/src/main/java/io/konig/showl/WorkbookToTurtleRequest.java) 
encapsulates the workbook `File` that must be loaded and the output directories 
into which Turtle files will be saved.  Enrich the `WorkbookToTurtleRequest` class by adding a new field (plus getters and setters) for the directory that will hold Turtle files for the new type of resource.

### 2. Update `KonigSchemagenMojo`

The `KonigSchemagenMojo` class contains the following method that builds the request object. 

```java
private WorkbookToTurtleRequest workbookToTurleRequest() {
  WorkbookToTurtleRequest request = new WorkbookToTurtleRequest();
  request.setWorkbookFile(workbook.getWorkbookFile());
  request.setOwlOutDir(workbook.owlDir(defaults));
  request.setShapesOutDir(workbook.shapesDir(defaults));
  request.setGcpOutDir(workbook.gcpDir(defaults));
  return request;
}
```
Update this method so that the request captures the directory that you introduced in Step 1.  This will typically involve enriching [WorkbookProcessor](https://github.com/konigio/konig/blob/ae9d9bf2cf5ec4127c76f0796e43dcf0bdf27902/konig-maven-common/src/main/java/io/konig/maven/WorkbookProcessor.java) to supply the directory from the Mojo configuration within 
the maven project. 

### 3. Update the `transform` method

The `transform` method of `WorkbookToTurtleTransformer` uses `TurtleGenerator` to emit Turtle files for various
resource types.  Here's a snippet that shows the design pattern...

```java
public void transform(WorkbookToTurtleRequest request) throws IOException, SpreadsheetException, RDFHandlerException {
  File workbookFile = request.getWorkbookFile();
  File owlOutDir = request.getOwlOutDir();
  File shapesOutDir = request.getShapesOutDir();
  File gcpOutDir = request.getGcpOutDir();
  // TODO: Add file for the directory where your new Turtle files will be saved.

  if (workbookFile == null) {
    throw new SpreadsheetException("workbookFile must be defined");
  }
  if (!workbookFile.exists()) {
    throw new SpreadsheetException("File not found: " + workbookFile);
  }
  FileInputStream input = new FileInputStream(workbookFile);
  try {

    ...
    
    TurtleGenerator turtleGenerator = new TurtleGenerator();
    if (gcpOutDir != null) {
      turtleGenerator.generateAll(GCP.GoogleCloudSqlInstance, gcpOutDir, graph);
    }
    
    // TODO: Add if statement for the new resource type that you want to support.
    
  } finally {
    input.close();
  }
}
```



