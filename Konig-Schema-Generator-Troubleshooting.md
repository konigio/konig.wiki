This page contains tips for troubleshooting problems with the Konig Schema Generator

# Failed to match the following properties

Sometimes the Konig Schema Generator fails with stack trace like the following...

```
Caused by: io.konig.transform.ShapeTransformException: Failed to match the following properties:
   email
   telephone
	at io.konig.transform.proto.SimplePropertyMapper$Worker.run(SimplePropertyMapper.java:104)
        ...
```

This error occurs because the system is not able to find a mapping of the source shapes to some target shape.

This could be a legitimate error because there is no possible way to generate the target shape.  However, it
may also be the case that you did not intend for the system to attempt to provide a mapping for the target shape.

In this case, the simplest solution is to disable the schema transformation altogether.  This can be done in two places within the Maven configuration as shown in the examples below.

## Disable Transforms in AWS
```
<amazonWebServices>
	<enableAuroraTransform>true</enableAuroraTransform>
</amazonWebServices>
```

## Disable Transforms in Google Cloud Platform
```
<googleCloudPlatform>
	<enableBigQueryTransform>false</enableBigQueryTransform>
	<enableMySqlTransform>false</enableMySqlTransform>
</googleCloudPlatform>
```