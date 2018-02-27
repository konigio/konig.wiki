`CamelRouteGenerator` is a class that will be used to generate a data processing pipeline expressed as a Camel route.  This design document proposes an approach to implementing such a generator.

Let's begin with some basic configuration details.

# Configuration Details

1. Each shape is associated with a [vendor-specific media type](https://www.safaribooksonline.com/library/view/rest-api-design/9781449317904/ch04s02.html#_vendor_specific_media_types).
2. For each source shape, we have an S3 bucket that contains CSV (or JSON) files with data that  
   conforms to that shape.
3. Each data file in S3 has a user-defined metadata field named `x-amz-meta-content-type` whose value is the vendor-specific media type for the data

At a high level, the implementation consists of the algorithm described in the next section.

# Camel Route Generation Algorithm

1.  Read the Shape dependency graph into memory.  This is the graph consisting of `konig:derivedFrom` relationships between shapes.
2. For each vertex `sourceShape` in the graph do:
   a. Let `targetSet` be the set of vertices `v` that match the pattern `v` `konig:derivedFrom` `sourceShape` for the given `sourceShape`.  
   b. If `targetSet` contains a single member `targetShape` which is derived only from `sourceShape`, then
      i. Let `objectS3Bucket` be the AWS S3 `DataSource` associated with the `object`. (If null abort.)
      ii. Let `snsTopic` be the SNS Topic to which notifications are sent with a new file is added to `objectS3Bucket`. 
      iii. Generate an HTTP endpoint to receive 

      iv. Let `stagingTable` be the Aurora Table used to stage data from the S3 bucket.
   c. Otherwise,
      i. Throw an exception indicating that we do not yet support this use case.