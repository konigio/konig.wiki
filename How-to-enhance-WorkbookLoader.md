The Konig toolkit can generate resources from a semantic model contained in a spreadsheet.  The [WorkbookLoader](https://github.com/konigio/konig/blob/master/konig-spreadsheet/src/main/java/io/konig/spreadsheet/WorkbookLoader.java) class is responsible for loading information from a spreadsheet into an in-memory [Graph](https://github.com/konigio/konig/blob/master/konig-core/src/main/java/io/konig/core/impl/MemoryGraph.java).  The [WorkbookToTurtle](https://github.com/konigio/konig/blob/master/konig-schemagen/src/main/java/io/konig/showl/WorkbookToTurtleTransformer.java) class is responsible for saving the semantic model as a collection of [Turtle](https://www.w3.org/TR/turtle/) files.

This article explains how you can make enhancements to the `WorkbookLoader` class.

# Overview

Let's start with a brief overview of the `WorkbookLoader`.

This class has a number of fields with getters and setters. The method responsible for loading information from a `Workbook` and storing it in a `Graph` is `load(Workbook book, Graph graph)`.  This method delegates to an inner `Worker` class.  The purpose of the inner class is to store a bunch of transient fields that are used only for the scope of the `load` operation.

# Adding support for a new column

Use the following procedure to add support for a new column in the spreadsheet

1. Add a static field for the name that appears in the column header
2. Declare a private field in the `Worker` class to store the position of your column (i.e. the column index)
3. Set the value of the column position.
4. Read data from a cell in the given column
5. Store the value in the Graph

Let's take a closer look at each of these tasks.

## Add a static field for the column header

There are static fields for the names that appear in the column headers.
Here's a partial list of those static fields...

```
private static final String ONTOLOGY_NAME = "Ontology Name";
private static final String COMMENT = "Comment";
private static final String NAMESPACE_URI = "Namespace URI";
private static final String PREFIX = "Prefix";
private static final String IMPORTS = "Imports";
...
```

If you need to add support for a new column, you'll need to add a new static field to the list.

## Declare a field to store the column position

The `Worker` inner class has a collection of fields that store the positions (i.e. index) for the various columns.

Here's a partial listing of those fields...

```
private int ontologyNameCol = UNDEFINED;
private int ontologyCommentCol = UNDEFINED;
private int namespaceUriCol = UNDEFINED;
private int prefixCol = UNDEFINED;
private int importsCol = UNDEFINED;
```

By convention, these fields end with the suffix `Col`.  Add a new field for the column you want to support.

## Set the value of the column position.

There are nine different types of sheets that can appear in a workbook.  For each type of sheet there is a 
method that reads the header row and stores the position of each column.

Here's the list of methods that store column positions for the various types of sheets:

* `readClassHeader(sheet)`
* `readGoogleCloudSqlHeader(sheet)`
* `readIndividualHeader(sheet)`
* `readLabelHeader(sheet)`
* `readOntologyHeader(sheet)`
* `readPropertyConstraintHeader(sheet)`
* `readPropertyHeader(sheet)`
* `readSettingHeader(sheet)`
* `readShapeHeader(sheet)`

You'll need to modify the appropriate method for the type of sheet that contains the new column that you want to support.
There are two things for you to do:

1.  Initialize your column position field to the UNDEFINED state.
2.  In the `switch` statement, set the value of the column position.

Here's a listing of the `readOntologyHeader` method with comments showing where you would make changes.

```java
private void readOntologyHeader(Sheet sheet) throws SpreadsheetException {

  ontologyNameCol = UNDEFINED;
  ontologyCommentCol = UNDEFINED;
  namespaceUriCol = UNDEFINED;
  prefixCol = UNDEFINED;
  importsCol = UNDEFINED;
  // TODO:  Initialize your column position field here

  int firstRow = sheet.getFirstRowNum();
  Row row = sheet.getRow(firstRow);

  int colSize = row.getLastCellNum() + 1;
  for (int i = row.getFirstCellNum(); i < colSize; i++) {
    Cell cell = row.getCell(i);
    if (cell == null) {
      continue;
    }
    String text = cell.getStringCellValue();
    if (text != null) {
      text = text.trim();

      switch (text) {
      case ONTOLOGY_NAME:
        ontologyNameCol = i;
        break;
      case COMMENT:
        ontologyCommentCol = i;
        break;
      case NAMESPACE_URI:
        namespaceUriCol = i;
        break;
      case PREFIX:
        prefixCol = i;
        break;
      case IMPORTS:
        importsCol = i;
        break;
      // TODO: Add a case statement for your column here
      }
    }
  }
  ...
}
````

## Read data from a cell in the given column

For each type of sheet, there is a method that loads a single row of data from the sheet 
and stores it in the `Graph`.

Here's a list of those methods...
```
* `loadClassRow`
* `loadGoogleCloudSqlInstanceRow`
* `loadIndividualRowRow`
* `loadLabelRow`
* `loadOntologyRow`
* `loadPropertyConstraintRow`
* `loadPropertyRow`
* `loadSettingsRow`
* `loadShapeRow`
```
You'll need to add some code that reads the value for the new column you want to support.

Consider, for example, the following snippet from `loadOntologyRow`...

```java
private void loadOntologyRow(Row row) throws SpreadsheetException {

  Literal ontologyName = stringLiteral(row, ontologyNameCol);
  Literal comment = stringLiteral(row, ontologyCommentCol);
  String namespaceURI = stringValue(row, namespaceUriCol);
  Literal prefix = stringLiteral(row, prefixCol);
  List<String> importList = imports(row, importsCol);
  // TODO: Add code here to read values for new columns
  ...
```

## Store the value in the Graph

Once you have read the value from the spreadsheet cell, you need to store that value in the RDF Graph.
In an RDF model, all properties are stored as (`subject`, `predicate`, `object`) triples.
Each triple represents one *edge* in the graph.

The following snippet shows how values from an Ontology sheet are stored in the graph.

```java
  URI subject = uri(namespaceURI);

  edge(subject, RDF.TYPE, OWL.ONTOLOGY);
  edge(subject, VANN.preferredNamespacePrefix, prefix);
  edge(subject, RDFS.LABEL, ontologyName);
  edge(subject, RDFS.COMMENT, comment);
  // TODO: Put code that adds edges for new columns here
```

