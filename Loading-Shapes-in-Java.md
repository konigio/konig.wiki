Konig includes a Java library for manipulating SHACL Shape instances.

Typically, you will load Shape descriptions from Turtle using a block of code like this...

```
   MultiCloudShapeConfig.init();

   NamespaceManager nsManager = new MemoryNamespaceManager();
   Graph graph = new MemoryGraph(nsManager);
   ShapeManager shapeManager = new ShapeManager();

   RdfUtil.loadTurtle(sourceDir, graph, shapeManager);
```

Then you can access Java `Shape` objects using methods provided by the `shapeManager`.

The first line in the snippet above is important.  It configures your application or test case so that it knows how to map RDF classes to Java classes.  

Use `MultiCloudShapeConfig.init()` if your application or test cases uses both AWS and Google Cloud Platform.

If you are only using AWS, then you could use `AwsShapeConfig.init()` instead.
Similarly, if you are only using Google Cloud Platform, you could use `GcpShapeConfig.init()`.