We say that a SHACL `NodeShape` is suitable for use in an RDBMS if it satisfies the following conditions:

1.  There are no nested properties (i.e. `sh:shape` is not defined for any property)
2.  There are no repeated properties (i.e. `sh:maxCount` is equal to `1` for all properties)
3.  The local name of every property is expressed in SNAKE_CASE (all upper case with words separated by underscores)

Shapes that satisfy these conditions belong to the OWL class named `konig:RdbmsNodeShape`.

# Generating RDBMS Shapes from other Shapes

We often have shapes that are suitable for use in an RDBMS.  Logical shapes and shapes that describe JSON structures frequently contain nested and/or repeated fields, and those shapes typically use camelCase rather than SNAKE_CASE naming conventions.

You can use Konig to generate `RdbmsNodeShape`s from shapes that are not themselves suitable for use in an RDBMS.  The generated shapes have the same information content as the original shapes.  But they may be restructured in the following ways:

1.  Nested properties will be flattened or replaced with foreign key references.
2.  Repeated properties will be removed and replaced by association entities.
3.  Names for properties will be converted to SNAKE_CASE (if necessary).

The `konig:rdbmsOriginShape` relationship expresses the association between an `RdbmsNodeShape` and the original shape from which it was generated.

To tell Konig that you want it to generate an `RdbmsNodeShape`, you just need to provide a name for the generated shape, and create the relationship to the origin shape.

Suppose, for example, that you have a logical shape named `example:LogicalPersonShape` and you want to generate `example:RdbmsPersonShape`.  You simply need to assert the following statement...
```
   example:RdmsPersonShape konig:rdbmsOriginShape example:LogicalPersonShape .
```

