Typically, one generates SHACL statements from the information in a Spreadsheet Workbook.  Sometimes, however, it is necessary to go in the opposite direction – load a collection of SHACL statements into a Workbook.  This inverse operation is tricky because it is challenging to choose the appropriate template for a given `DataSource` and to determine which custom parameters need to be passed to the template. 

The component responsible for editing a Workbook based on a graph of OWL and SHACL statements is called 
a `WorkbookEditor`. This article explains how the `WorkbookEditor` addresses the challenges mentioned above.

## Available Templates

A workbook may reference data source templates from two different locations: 

* Default Templates available from the classpath
* Custom Templates available from the local file system

Internally, the `WorkbookEditor` maintains a map whose key is the URI for a `DataSource` type (e.g. `http://www.konig.io/ns/core/GoogleBigQueryTable`) and whose value is the set of names for templates that
generate descriptions of the specified Data Source type (e.g. `BigQueryTable`, `BigQueryCsvBucket`, `BigQueryCurrentState`).  Here's the definition of that map:

```java
  private Map<URI, Set<String>> templateNamesByDataSourceType = new HashMap<>();
```
This map contains all the available templates from both locations (classpath and file system).
We explain how this map is used below.

## Algorithm for choosing templates

`WorkbookEditor` uses the following algorithm to choose the data source template(s) for a given Shape.

| Parameter  | Description |
|------------|-------------|
| shape      | The shape whose data source templates are to be identified. |
| settings   | The collection of configuration settings from the workbook |

**Returns** the set of names for the selected templates.

```
Begin Function chooseTemplates(shape, settings)
   # Get the set of candidate templates
   Initialize candidateTemplates as an empty Set.
   For each DataSource ds associated with the given shape, do
      For each type declared by ds, do
         Let S = templateNamesByDataSourceType.get(type)
         Add all names from S to candidateTemplates.
      End Loop
   End Loop

   # Rank each candidate based on the degree to which its output 
   # matches the supplied SHACL statements.  Store the rankings in a list

   Initialize rankingList as an empty List.

   For each template in candidateTemplates, do
      add rank(template) to rankingList
   End Loop

   sort rankingList
End Function
```


