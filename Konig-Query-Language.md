The Konig ontology extends the W3C SHACL standard in several ways. One of these extensions allows you to provide a formula for properties within a Node Shape.  There are two main cases for using formulas: 

1.  Add a *derived* property that is not part of the Shape itself, but which can be computed from other properties in the Shape.
2.  Define the business logic for an ETL process that will construct the target Shape from other source Shapes.

This article provides an introduction to the Konig Query Language (KQL) – the language used to express formulas.

### Related Languages
The Konig Query Language borrows features from the following syntaxes:

1. [SPARQL](https://www.w3.org/TR/sparql11-query/) (including [SPARQL Property Paths](https://www.w3.org/TR/sparql11-query/#propertypaths)).
2. [Gremlin](https://tinkerpop.apache.org/gremlin.html)

KQL is, first and foremost, a graph traversal language.  Starting from some target node that matches a given Node Shape, KQL allows you to describe a path from that node to some other, equivalent data value.  Or you can construct a value that combines information from several other nodes. 
 
Here's a list of the key features:

* Outbound Navigation
* Inbound Navigation
* Filters
* Aggregregations

We discuss these features below.

# Outbound Navigation

Suppose you are given a description of a `Person` in JSON like this:

```Javascript
{
  "FIRST_NAME" : "Alice",
  "LAST_NAME" : "Jones"
}
```

This structure might describe data in some source system using a bespoke schema.  We want to 
specify how this data maps to a canonical structure based on the [Schema.org](http://schema.org/) model.

We want to define the following mappings:

*  `FIRST_NAME` ↦ `<http://schema.org/givenName>`  
*  `LAST_NAME` ↦ `<http://schema.org/familyName>`

Consider the mapping of `FIRST_NAME`.  To obtain the value of this property from the 
canonical model (in this case defined by *Schema.org*), you would start from a Person node and then navigate out to the `givenName` property.  That traversal can be expressed by a formula like this:

```
   .givenName
```

The dot (`.`) means navigate out from your target node along the edge labeled `givenName`.

Technically, this formula is not valid because we have not specified the namespace for the `givenName` property.

There are several ways to include the namespace to produce a valid formula.  Here are some possibilities:

## OPTION 1:  Use fully-qualified property names
```
.<http://schema.org/givenName>
```

You can use a fully-qualified IRI to name the property – enclosed in angle brackets.

## OPTION 2: Predefine terms using fully-qualified IRIs
```
@term givenName <http://schema.org/givenName>

.givenName
```

The `@term` directive gives the fully-qualified IRI for `givenName` so that the short name can appear in the formula.

## OPTION 3: Use Compact IRIs
```
@prefix schema: <http://schema.org/> .

.schema:givenName
```

You can define a namespace prefix using Turtle synatax as shown above, and then use those prefixes in your formula.

## OPTION 4: Prefine terms using Compact IRIs
```
@prefix schema: <http://schema.org/> .
@term givenName schema:givenName

.givenName
```

Alternatively, you can use a namespace prefix in the `@term` directive.




