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

* readClassHeader(sheet)
* readGoogleCloudSqlHeader(sheet)
* readIndividualHeader(sheet)
* readLabelHeader(sheet)
* readOntologyHeader(sheet)
* readPropertyConstraintHeader(sheet)
* readPropertyHeader(sheet)
* readSettingHeader(sheet)
* readShapeHeader(sheet)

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
* loadClassRow
* loadGoogleCloudSqlInstanceRow
* loadIndividualRowRow
* loadLabelRow
* loadOntologyRow
* loadPropertyConstraintRow
* loadPropertyRow
* loadSettingsRow
* loadShapeRow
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
# Add support for a new type of Sheet
The `WorkbookLoader` supports many different kinds of sheets (i.e. tabs) in a workbook. 
Each type of sheet is identified by the presence of certain columns that are unique to that type.

To add support for a new type of sheet, follow the steps listed below:

1. Add static fields that assign distinct bits to the columns that are used to identify the new type of sheet.
2. Add a static field that represents the new type of sheet.  The value of this field is a bit string consisting of the bits for the columns from the first step.
3. Update the `sheetType` method.
4. Add a method to load a single row from a sheet of the new type.
5. Add a method to load all rows from a sheet of the new type.
6. Update the `loadSheet` method.

We discuss these steps in detail below.

## 1. Assign bits to columns

The `WorkbookLoader` class contains the following static fields:

```java
	private static final int COL_NAMESPACE_URI = 0x1;
	private static final int COL_CLASS_ID = 0x2;
	private static final int COL_PROPERTY_PATH = 0x4;
	private static final int COL_PROPERTY_ID = 0x4;
	private static final int COL_INDIVIDUAL_ID = 0x8;
	private static final int COL_SHAPE_ID = 0x10;
	private static final int COL_SETTING_NAME = 0x20;
	private static final int COL_INSTANCE_NAME = 0x40;
	private static final int COL_LABEL = 0x80;
```
To this list, add a static field for each column that will be used to identify the new type of sheet.
Typically, there will be a single column that is unique to the given type of sheet.  In that case, you'll 
just need to add a single static field. In rare cases, you will need the presence of a combination of
columns to identify the sheet type.  In those cases, you'll need to add multiple static fields (or reuse
existing fields in combination with the new one you added).

Make sure that the value you assign is a single bit (i.e. a power of 2) that does duplicate any of the 
existing bits.

Notice that COL_PROPERTY_PATH and COL_PROPERTY_ID have the same value.  This exception to the 
rule occurs because we renamed the "Property Id" column to "Property Path" and we need to preserve 
backward compatibility. 

## 2. Add a field that represents the new type of sheet

The `WorkbookLoader` class contains the following static fields:

```
	private static final int SHEET_ONTOLOGY = COL_NAMESPACE_URI;
	private static final int SHEET_CLASS = COL_CLASS_ID;
	private static final int SHEET_PROPERTY = COL_PROPERTY_ID;
	private static final int SHEET_INDIVIDUAL = COL_INDIVIDUAL_ID;
	private static final int SHEET_SHAPE = COL_SHAPE_ID;
	private static final int SHEET_PROPERTY_CONSTRAINT = COL_SHAPE_ID | COL_PROPERTY_PATH;
	private static final int SHEET_SETTING = COL_SETTING_NAME;
	private static final int SHEET_DB_INSTANCE = COL_INSTANCE_NAME;
	private static final int SHEET_LABEL = COL_LABEL;
```

Each field is a bit string that represents a different type of sheet (i.e. tab) in the workbook.
The value consists of an OR list of the bits for the columns that uniquely identify the type of sheet.

Add a static field for the new type of sheet that you want to support.

## 3. Update the `sheetType` method.

The `sheetType` method scans the header row of a given sheet and returns the bit string for the sheet type.

Here's the implementation:

```
private int sheetType(Sheet sheet) {
  int rowNum = sheet.getFirstRowNum();

  Row header = sheet.getRow(rowNum);
  if (header == null) {
    return 0;
  }

  int colSize = header.getLastCellNum() + 1;

  int bits = 0;

  for (int i = header.getFirstCellNum(); i < colSize; i++) {
    Cell cell = header.getCell(i);
    if (cell == null)
      continue;
    String name = cell.getStringCellValue();

    switch (name) {
    case NAMESPACE_URI:
      bits = bits | COL_NAMESPACE_URI;
      break;
    case CLASS_ID:
      bits = bits | COL_CLASS_ID;
      break;

    case PROPERTY_PATH:
    case PROPERTY_ID:
      bits = bits | COL_PROPERTY_PATH;
      break;
    case INDIVIDUAL_ID:
      bits = bits | COL_INDIVIDUAL_ID;
      break;
    case SHAPE_ID:
      bits = bits | COL_SHAPE_ID;
      break;
    case SETTING_NAME:
      bits = bits | COL_SETTING_NAME;
      break;
    case INSTANCE_NAME:
      bits = bits | COL_INSTANCE_NAME;
      break;

    case LABEL:
      bits = bits | COL_LABEL;
      break;
    }
  }

  return bits;
}
```
Update the switch statement to include cases for the columns that you introduced in Step 1.


## 4. Add a method to load one row from the new type of sheet

The `WorkbookLoader$Worker` class contains methods that load data for a single row of each type of sheet.
For instance, it has the following methods:

* `loadGoogleCloudSqlInstanceRow`
* `loadSettingsRow`
* `loadLabelRow`
* `loadPropertyConstraintRow`
* `loadShapeRow`
* `loadIndividualRow`
* `loadPropertyRow`
* `loadClassRow`
* `loadOntologyRow`

You'll need to add a similar method for the new type of sheet that you want to support.
Take a look at the above methods for inspiration.  See also 
[Adding support for a new column](#adding-support-for-a-new-column).


## 5. Add a method to load all rows from a sheet of the new type.

For each type of sheet, there is a method that loads all rows from a sheet of the given type.

In particular, we have the following methods:

* `loadSettings`
* `loadLabels`
* `loadPropertyConstraints`
* `loadIndividuals`
* `loadProperties`
* `loadClasses`
* `loadOntologies`
* `loadShapes`
* `loadGoogleCloudSqlInstance`

You will need to implement a similar method for the new type of sheet that you want to support.

These methods have the following general structure...

```java
private void loadXXX(Sheet sheet) throws SpreadsheetException {
  readXXXHeader(sheet);
  int rowSize = sheet.getLastRowNum() + 1;

  for (int i = sheet.getFirstRowNum() + 1; i < rowSize; i++) {
    Row row = sheet.getRow(i);
    try {
      loadXXXRow(row);
    } catch (Throwable e) {
      error(e);
    }
  }
}
```

You would replace `XXX` with a suitable name for the type of entity that is described in the sheet.

Notice that you will also need to implement a `readXXXHeader` method.

## 6. Update the `loadSheet` method

The `loadSheet` method figures out what type of sheet is currently being processed and invokes the
appropriate method to load data.

Here's the implementation:

```java
private void loadSheet(SheetInfo info) throws SpreadsheetException {

  Sheet sheet = book.getSheetAt(info.sheetIndex);
  int bits = info.sheetType;

  switch (bits) {
  case SHEET_ONTOLOGY:
    loadOntologies(sheet);
    break;
  case SHEET_CLASS:
    loadClasses(sheet);
    break;
  case SHEET_PROPERTY:
    loadProperties(sheet);
    break;
  case SHEET_INDIVIDUAL:
    loadIndividuals(sheet);
    break;
  case SHEET_SHAPE:
    loadShapes(sheet);
    break;
  case SHEET_PROPERTY_CONSTRAINT:
    loadPropertyConstraints(sheet);
  case SHEET_SETTING:
    loadSettings(sheet);
    break;

  case SHEET_DB_INSTANCE:
    loadGoogleCloudSqlInstance(sheet);
    break;

  case SHEET_LABEL:
    loadLabels(sheet);
    break;

  }
}
```

You'll need to add a new case for your the new type of sheet that you want to support
