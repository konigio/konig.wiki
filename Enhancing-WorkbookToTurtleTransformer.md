The [WorkbookToTurtleTransformer](https://github.com/konigio/konig/blob/ae9d9bf2cf5ec4127c76f0796e43dcf0bdf27902/konig-schemagen/src/main/java/io/konig/showl/WorkbookToTurtleTransformer.java) class loads the contents of a workbook into an in-memory RDF Graph, and then exports resources to a collection of Turtle (*.ttl) files.

This article explains how to enhance `WorkbookToTurtleTransformer` to export a new type of resource.

### Overview