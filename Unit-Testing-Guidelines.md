When developing JUnit test cases, please follow the guidelines below.

1. If your test case depends on a semantic model (and almost every test case will), please add a spreadsheet for your model to the [konig_test](https://drive.google.com/open?id=0B7Qzpbl1S_hPMXpqSWRkb0pUM2c) folder in Google Drive.
2. Unless you are testing `WorkbookLoader`, you should precompute the OWL and/or SHACL descriptions from the spreadsheet and copy them into your `test/resources` folder.  You should NOT run the `WorkbookLoader` in your test case because it is an expensive operation, and we want the test cases to run fast.  Here's the simplest way to generate the OWL and SHACL descriptions:
   i. Modify the [pom.xml](https://github.com/konigio/konig-examples/blob/master/sheet-download/pom.xml) file from the `sheet-download` example so that it points to your spreadsheet.
   ii. Run `mvn clean generate-sources` in the `sheet-download` project.
   iii. Copy the output from `sheet-download/target/generated/rdf` to the appropriate subfolder under `test/resources` in your project.
3. If the test case writes to the file system, all output should be located under the `target` directory, never under the `src` directory.