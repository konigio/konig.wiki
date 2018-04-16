The Konig *Data Catalog* solution breaks down into two logical capabilities:

1. The ability to generate static HTML pages that comprise the Data Catalog.
2. The ability to publish those static HTML pages to a web server, also known as the *Content System*.

The *Content System* is a generic application for hosting static files on the web. In other words, the content system can (in principle) host other kinds of artifacts besides Data Catalog web pages.

The Konig *Data Catalog* solution consists of the following components:

|Component |  Maven Project | Description  |
|----------|----------------|-------------------------------------------------------------|
|**Data Catalog Generator**| `konig-data-catalog` | Generates static HTML pages that implement the Data Catalog. |
|**Data Catalog Maven Plugin**| `konig-data-catalog-maven-plugin` | Allows you to invoke the *Data Catalog Generator* from Maven. |
|**Content&nbsp;System&nbsp;Client&nbsp;Common**| `konig-content-system-common` | Code shared between *App Engine Content System*  and *Content System Client* |
|**App Engine Content System**| `konig-content-system-gae` | An implementation of the Content System in Google App Engine |
|**Content System Client**| `konig-content-system-client` | A Java library that can be used to publish files to the *Content System Web Application".|
|**Content System Maven Plugin**| <code>konig&#8209;content&#8209;system&#8209;maven&#8209;plugin</code> | Allows you to invoke the *Content System Client* from Maven. |
|**Project Generator**| `konig-maven-project-generator` | A tool which generates maven projects of various sorts.  It includes the ability to generate a project that uses the *Data Catalog Maven Plugin* to generate the static HTML files and the *Content System Maven Plugin* to publish those files to the *App Engine Content System* |
|**Konig Schema Generator Maven Plugin**| `konig-schemagen-maven-plugin` | Allows you to invoke the *Project Generator* from Maven and thereby create a Maven project that will build and publish a data catalog. |