We say that a SHACL `NodeShape` is suitable for use in an RDBMS if it satisfies the following conditions:

1.  There are no nested properties (`sh:shape` is not defined for any property)
2.  There are no repeated properties (`sh:maxCount` is equal to `1` for all properties)
3.  The local name of every property is expressed in SNAKE_CASE (all upper case with words separated by underscores)

Shapes that satisfy these conditions belong to the OWL class named `konig:RdbmsNodeShape`.

# Generating RDBMS Shapes from other Shapes

Not all shapes are suitable for use in an RDBMS.  Logical shapes and shapes that describe JSON structures frequently contain nested and/or repeated fields, and those shapes typically use camelCase rather than SNAKE_CASE naming conventions.

You can use Konig to generate `RdbmsNodeShape`s from shapes that are not themselves suitable for use in an RDBMS.  The generated shapes have the same information content as the original shapes.  But they may be restructured in the following ways:

1.  Nested entities in a one-to-one relationship will be flattened.
2.  One-to-many relationships will be expressed in the reverse direction (many-to-one).
3.  Many-to-many relationships will be expressed using association entities.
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

The sections below explain the rules that Konig uses when generating an RDBMS Shape.

## Namespace for SNAKE_CASE names
The RDBMS Shape Generator will replace property names with SNAKE_CASE when necessary.  The newly minted
property names will be defined within a namespace specified by the configuration parameter named 
`konig.rdbms.columnNamespace`.

For instance, in your Maven configuration you might specify the following property...

```xml
  <properties>
    <konig.rdbms.columnNamespace>http://example.com/ns/alias/</konig.rdbms.columnNamespace>
  </properties>

```

With this configuration, the property named `<http://schema.org/givenName>` would be replaced with a new property named `<http://example.com/ns/alias/GIVEN_NAME>`.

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

#### Naming convention for flattened fields

Konig uses the following conventions for naming flattened fields:

1. Names for all path elements will be replaced by abbreviations if a matching abbreviation exists
2. Names are converted to SNAKE_CASE
3. Path elements are separated by double underscores (`__`)

We'll discuss abbreviations later.

In the example above, the postal code of a person is accessed via the following path (in [KQL](./Konig-Query-Language)):
```
  .address.postalCode
```

This path has two elements: `address` and `postalCode`.  Thus, according to the rules, the flattened property is named `ADDRESS__POSTAL_CODE`.

When nested entities are flattened, the generated `RdbmsNodeShape` may end up with a very large number of columns or
an unacceptably large maximum row size.  See [Large Rows](#Large-Rows) for a discussion that explains how Konig
handles these situations.

The `sh:PropertyShape` entities in the generated RDBMS shape will have formula's that provide a mapping to the canonical structure.

If the property in the origin Shape already has a formula, it will be copied to the corresponding property in the RDBMS Shape.  If, on the other hand, the property in the origin Shape does not have a formula, the corresponding property will have a formula given by the path in the origin shape.

For instance, the `ADDRESS_POSTAL__CODE` property will specify the following formula

```
   .address.postalCode
```

### Association Entities

A nested entity will be flattened only if it has `maxCount = 1`.  If `maxCount` is greater than 1, the nested
entities will be described by association entities.  There are cases to consider:

1. One-to-Many Relationships
2. Many-to-Many Relationships

We discuss these cases below.

#### One-to-Many relationships

Suppose you have the following JSON document:

```javascript
{
  "id" : "http://example.com/person/alice",
  "givenName" : "Alice",
  "familyName" : "Jones",
  "contactPoint" : [{
    "contactType" : "HomePhone",
    "telephone" : "555-123-4567"
  }, {
    "contactType" : "MobilePhone",
    "telephone" : "555-123-9876"
  }]
}
```

This is an example of a one-to-many relationship.  Alice has many phone numbers, but each phone number has only one
Person who owns it (Alice).

Here are the rules for identifying a one-to-many relationship:

1.  The property through which the child entity is accessed allows for multiple values (`sh:maxCount` is undefined or has a value greater than 1).
2.  One of the following conditions is satisfied:
   a. The child entity is not a named individual (`sh:nodeKind` is not `sh:IRI`).
   b. The child entity is a named individual (`sh:nodeKind = sh:IRI`) but there is only one accessor for the child entity across the universe of all known shapes.

One-to-many relationships are handled by reversing the direction in which the relationship is asserted.  Whereas the origin shape asserts the relationship from parent to child, the RDBMS shapes assert the relationship from child to parent.

Thus, in the example above, the RDBMS representation would split the data into three separate records like this:
```
[
  {
    "ID" : "http://example.com/person/alice",
    "GIVEN_NAME" : "Alice",
    "FAMILY_NAME" : "Jones"
  }, {
    "PERSON_FK" : "http://example.com/person/alice",
    "CONTACT_TYPE" : "HomePhone",
    "TELEPHONE" : "555-123-4567"
  }, {
    "PERSON_FK" : "http://example.com/person/alice",
    "CONTACT_TYPE" : "MobilePhone",
    "TELEPHONE" : "555-123-9876"
  }
]
```

Notice that the RDBMS version of the child shape has a reference to the parent given by the `PERSON_FK`property.  
There are several different scenarios that determine the nature of the parent pointer.

##### Parent Pointers for One-to-Many relationships
Here are the scenarios:

`Case 1`
> *The accessor for the child entity does not have an inverse* AND <br/>
> *The parent entity is a named individual* AND <br/>
> *No other property on the parent entity has* `konig:primaryKey` *or* `konig:syntheticKey` *as its stereotype*

This is the case illustrated in the example above. The accessor for the child entity is `schema:contactPoint`.  This property does not have an inverse.  The parent entity in the example is the Person (Alice).  She is a named individual identified by the IRI `http://example.com/person/alice` and there is no other property in the parent shape that is designated as the primary key.

In this case, we have the following implementation:

| Feature                 | Rule                              |
|-------------------------|-----------------------------------|
| Name of Parent Pointer  | `{parent-owl-class-localname}_FK` |
| Value of Parent Pointer | The IRI for the parent entity     |





