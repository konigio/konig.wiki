It is customary to classify relationships according to the following possible degrees:

- one-to-one
- one-to-many
- many-to-one
- many-to-many


# Vocabulary for Relationship Degree

The Konig ontology defines the following terms.

| Term | Description |
|------|-------------|
| `konig:relationshipDegree` | An annotation property which specifies the relationship degree for a given RDF Property globally for a given OWL class.  The domain of this annotation property is `owl:Restriction` and its value is a member of the `konig:RelationshipDegree` enumeration. |
| `konig:shapeRelationshipDegree` | An annotation property which specifies the relationship degree for a given RDF Property locally within the scope of a SHACL Property Shape.  The domain of this annotation property is `sh:PropertyShape` and the value is a member of the `konig:RelationshipDegree` enumeration.|
| `konig:RelationshipDegree` | An enumeration class consisting of the following members: <br/> &bull; `konig:OneToOne` <br/> &bull; `konig:OneToMany` <br/> &bull; `konig:OneToMany` <br/> &bull; `konig:ManyToMany`|
| `konig:OneToOne` | Signifies a *one-to-one* relationship |
| `konig:OneToMany` | Signifies a *one-to-many* relationship |
| `konig:ManyToOne` | Signifies a *many-to-one* relationship |
| `konig:ManyToMany` | Signifies a *many-to-many* relationship |

The following example asserts that the `alumniOf` property on the `Person` class
expresses a many-to-many relationship.

```
schema:Person a owl:Class ;
  rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty schema:alumniOf ;
    konig:relationshipDegree konig:ManyToMany
  ]
.  
```

The following example asserts that the `alumniOf` property on the `Person` class
expresses a many-to-one relationship within the context of a particular Shape.

```
:PersonShape a sh:NodeShape ;
  sh:property [{
      sh:path schema:alumniOf ;
      rdfs:comment "The high-school from which the Person graduated" ;
      konig:relationshipDegree konig:ManyToOne
    }]
.    
```

The *Relationship Degree* of a property is closely related to the property's
maximum cardinality which specifies the maximum number
of values that the property can have.  An undefined (null) value for the
maximum cardinality signifies that there is no known upper bound on the number
of values that are permitted.  OWL offers several ways to specify the maximum
cardinality of a property globally.  SHACL uses `sh:maxCount` to specify the
maximum cardinality of a property within the context of a given `sh:PropertyShape`.

There are some important differences between relationship degree and maximum
cardinality.

First, maximum cardinality gives you information only about one direction of the
relationship. By contrast, relationship degree gives you information about both directions.

Second, with maximum cardinality alone, there is no way to specify unambiguously
that a property accepts an unlimited number of values.  You cannot distinguish
between a property with unbounded cardinality and one where the cardinality simply
is not known.

In principle, computing the `konig:relationshipDegree` should be a simple process;
we just identify the maximum cardinality for the property and its inverse.

In practice, the process can be challenging because the property might not
have an explicit inverse or it might not have a complete OWL description.  In
those cases, we need to make an educated guess based on the known set of SHACL
Shapes.

The remainder of this article explains how OWL and SHACL express maximum
cardinality, and how this information can be used to compute `konig:relationshipDegree`.

# Maximum Cardinality in OWL

In OWL, there are four terms that dictate the maximum cardinality of a property.

1. `owl:maxCardinality`
2. `owl:qualifiedMaxCardinality`
3. `owl:FunctionalProperty`
4. `owl:InverseFunctionalProperty`


We discuss each of these terms below.

## owl:maxCardinality

The term `owl:maxCardinality`  can be used as
shown in the following example.

```
schema:Person a owl:Class ;
  rdfs:subClassOf [
    a owl:Restriction;
    owl:onProperty schema:givenName ;
    owl:maxCardinality 1
  ]
.  
```

This example says that the `givenName` property on the `Person` class can have
at most one value.

## owl:qualifiedMaxCardinality

The `owl:qualifiedMaxCardinality` constraint is similar to `owl:maxCardinality`,
but it allows you to specify a maximum number of values of a given type.  

For instance, here's how you would use OWL to assert that person has exactly two
biological parents, one of which is a man and the other is a woman.

```
schema:Person a owl:Class ;
  rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty bio:parent ;
    owl:minCardinality 2
  ] , [
    a owl:Restriction ;
    owl:onProperty bio:parent ;
    owl:maxCardinality 2
  ] , [
    a owl:Restriction ;
    owl:onProperty bio:parent ;
    owl:onClass pext:Man
    owl:qualifiedMaxCardinality 1
  ] , [
    a owl:Restriction ;
    owl:onProperty bio:parent ;
    owl:onClass pext:Woman
    owl:qualifiedMaxCardinality 1
  ]
```



## owl:FunctionalProperty

A functional property is a property that can have at most one value.  In OWL,
you can specify that a given property is functional as shown in the following
example.

```
schema:givenName a owl:FunctionalProperty ;
  rdfs:domain schema:Person ;
  rdfs:range xsd:string
.  
```

## owl:InverseFunctionalProperty

An inverse functional property is a property that can serve as a unique key for
the individual that has that property.  In other words, it is a property whose
inverse is functional.

The following example states that a Book can be uniquely identified by its
ISBN; there is exactly one book that has a given ISBN value.

```
schema:isbn a owl:InverseFunctionalProperty ;
  rdfs:domain schema:Book ;
  rdfs:range xsd:string
.  
```

## Computing Maximum Cardinality in OWL

The following function computes the maximum cardinality of a Property according
to the OWL model.  A null return value indicates that the maximum cardinality is
unbounded or not known.

| Parameter | Description |
|---|---|
| p | The RDF Property whose maximum cardinality will be returned. |

```
Function owlMaxCardinality(p)

  If p is a FunctionalProperty, then return 1

  Let q be the inverse of p, given by a statement of one of the following the forms

    p owl:inverseOf q
    q owl:inverseOf p


  Let maxCardinality = MAX(p^owl:onProperty/maxCardinality)
  Let qualifiedMaxCardinality = MAX(p^owl:onProperty/qualifiedMaxCardinality)

  return MAX(maxCardinality, qualifiedMaxCardinality)

End Function
```

The pseudocode above utilizes a SPARQL property paths to compute the
`maxCardinality` and `qualifiedMaxCardinality`.

For instance, the property path
```
  p^owl:onProperty/maxCardinality
```

can be rendered as follows in Java:

```java
  g.v(p).in(OWL.onProperty).out(OWL.maxCardinality).toValueList();
```

# Maximum Cardinality in SHACL
The maximum cardinality of a property path in the context of a given Shape is given by the
`sh:maxCount` property.

The following function computes this largest such value over all shapes.


| Parameter | Description |
|---|---|
| p | A SHACL property path whose `maxCount` over all shapes will be returned. |

```
Function shMaxCount(p)

  Let max = 0
  For each NodeShape s, do
    For each PropertyNode q listed as a property of s, do
      If q.path ends with p, and q.maxCount is defined, then
        Let max = MAX(max, q.maxCount)
      End If
    End Loop
  End Loop

  Let i be the inverse of p

  If i exists, then
    Set max = MAX(max, ^i)
  End If

  If max = 0, then return null

  return max

End Function
```

# Computing Relationship Degree

The following function computes the relationship degree of a given property p.

```
Function relationshipDegree(p)

  If p.relationshipDegree is defined, then
    return p.relationshipDegree
  End If

  Let q be the inverse of p.

    Let left = null
    If q exists, then

      If q.relationshipDegree = konig:OneToOne, then
        return konig:OneToOne
      Else If q.relationshipDegree = konig:OneToMany, then
        return konig:ManyToOne
      Else If q.relationshipDegree = konig:ManyToOne, then
        return konig:OneToMany
      Else If q.relationshipDegree = konig:ManyToMany, then
        return konig:ManyToMany
      End If

      Set left = MAX(owlMaxCardinality(q), shMaxCount(q))
    End If

    Set left = MAX(left, shMaxCount(^p))

  Let right = MAX(owlMaxCardinality(p), shMaxCount(p))

  If left=1 and right=1, then return konig:OneToOne
  Else If left=1 and right!=1, then return konig:OneToMany
  Else If left!=1 and right=1, then return konig:ManyToOne
  Else If left!=1 and right!=1, then return konig:ManyToMany

End Function
```

In the functions listed above, the `MAX` function is implemented as follows:

```
Function MAX(a, b)

  If a is not null and b is not null, then
    If a > b, then return a
    Else return b
  End If

  If a is not null, then return a

  If b is not null, then return b

  return null
End Function
```
