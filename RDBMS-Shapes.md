We say that a SHACL `NodeShape` is suitable for use in an RDBMS if it satisfies the following conditions:

1.  There are no nested properties (`sh:shape` is not defined for any property)
2.  There are no repeated properties (`sh:maxCount` is equal to `1` for all properties)
3.  The local name of every property is expressed in SNAKE_CASE (all upper case with words separated by underscores)

Shapes that satisfy these conditions belong to the OWL class named `konig:RdbmsNodeShape`.

# Generating RDBMS Shapes from other Shapes

We often have shapes that are suitable for use in an RDBMS.  Logical shapes and shapes that describe JSON structures frequently contain nested and/or repeated fields, and those shapes typically use camelCase rather than SNAKE_CASE naming conventions.

You can use Konig to generate `RdbmsNodeShape`s from shapes that are not themselves suitable for use in an RDBMS.  The generated shapes have the same information content as the original shapes.  But they may be restructured in the following ways:

1.  Nested entities will be flattened or replaced with foreign key references.
2.  Repeated properties will be removed and replaced by association entities.
3.  Names for properties will be converted to SNAKE_CASE (if necessary).

The `konig:rdbmsOriginShape` relationship expresses the association between an `RdbmsNodeShape` and the original shape from which it was generated.

To tell Konig that you want it to generate an `RdbmsNodeShape`, you just need to provide a name for the generated shape, and create the relationship to the origin shape.

Suppose, for example, that you have a logical shape named `example:LogicalPersonShape` and you want to generate `example:RdbmsPersonShape`.  You simply need to assert the following statement...
```
   example:RdmsPersonShape konig:rdbmsOriginShape example:LogicalPersonShape .
```

This can be accomplished in a semantic model workbook by adding a row like this to a *Shapes* sheet...

| Shape Id                | Target Class  | RDBMS Origin Shape         |
|-------------------------|---------------|----------------------------|
|example:RdbmsPersonShape | schema:Person | example:LogicalPersonShape |

The sections below explains the rules that Konig uses when generating an RDBMS Shape.

## Handling Nested Entities

Nested properties will be flattened or replaced by foreign key references.  

### Flattening Nested Entities

By default, a nested entity with `sh:maxCount` equal to 1 will be flattened in the generated `RdbmsNodeShape`.

Consider the following JSON object.

```javascript
{
  "givenName" : "Alice",
  "familyName" : "Jones",
  "address" : {
    "addressLocality" : "Beverly Hills",
    "addressRegion" : "CA",
    "postalCode" : "90210"
  }
}
```

The `address` entity will be flattened to produce the following structure in the `RdbmsNodeShape`:
```javascript
{
   "GIVEN_NAME" : "Alice",
   "FAMILY_NAME" : "Jones",
   "ADDRESS__ADDRESS_LOCALITY" : "Beverly Hills",
   "ADDRESS__ADDRESS_REGION" : "CA",
   "ADDRESS__POSTAL_CODE" : "90210"
}
```

### Naming convention for flattened fields

Konig uses the following conventions for naming flattened fields:

1. Names for all path elements will be replaced by abbreviations if a matching abbreviation exists
1. Names are converted to SNAKE_CASE
2. Path elements are separated by double underscores (`__`)

We'll discuss abbreviations later.
https://github.com/konigio/konig/wiki/Konig-Query-Language
In the example above, the postal code of a person is accessed via the following path (in [KQL](../Konig_Query_Language)) from the root Person entity:
```
  .address.postalCode
```

This path has two elements: `address` and `postalCode`.  Thus, according to the rules, the flattened property is named `ADDRESS__POSTAL_CODE`.

When nested entities are flattened, the generated `RdbmsNodeShape` may end up with a very large number of columns or
an unacceptably large maximum row size.  

