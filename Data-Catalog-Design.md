The Konig *Data Catalog* solution breaks down into two logical capabilities:

1. The ability to generate static HTML pages that comprise the Data Catalog.
2. The ability to publish those static HTML pages to a web server, also known as the *Content System*.

The *Content System* is a generic application for hosting static files on the web. In other words, the content system can (in principle) host other kinds of artifacts besides Data Catalog web pages.

The Konig *Data Catalog* solution consists of the following Maven projects:

|  Maven Project | Description  |
|----------------|-------------------------------------------------------------|
| konig-data-catalog | *Data Catalog Generator*: generates static HTML pages that implement the Data Catalog. |
| konig-data-catalog-maven-plugin | *Data Catalog Maven Plugin*: Allows you to invoke the *Data Catalog Generator* from Maven. |
| konig-content-system-common | *Content System Client Common*:  Code shared between *App Engine Content System*  and *Content System Client* |
| konig-content-system-gae | *App Engine Content System*: An implementation of the Content System in Google App Engine |
| konig-content-system-client | *Content System Client*:  A Java library that can be used to publish files to the *Content System Web Application".|
| konig-content-system-maven-plugin | *Content System Maven Plugin*: Allows you to invoke the *Content System Client* from Maven. |
| konig-maven-project-generator | *Project Generator*: A tool which generates maven projects of various sorts.  It includes the ability to generate a project that uses the *Data Catalog Maven Plugin* to generate the static HTML files and the *Content System Maven Plugin* to publish those files to the *App Engine Content System* |
| konig-schemagen-maven-plugin | "Konig Schema Generator Maven Plugin*: Allows you to invoke the *Project Generator* from Maven and thereby create a Maven project that will build and publish a data catalog. |