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

 If q exists and q is an InverseFunctional Property, then return 1

 Let R be the set of set
End Function
```

# Maximum Cardinality in SHACL
The maximum cardinality of a property in the context of a given Shape is given by the
`sh:maxCount` property.

The maximum cardinality of a property in general

The following function computes the cardinality of a directed property.

| Parameter | Description |
|-----------|-------------|
| p         | The property whose maximum cardinality is to be computed |


```
Function maxCardinality(p)

  Initialize owlMax = null .

  If the domain of p has an owl:maxCardinality constraint on p, then
    Let owlMax be the value given by that constraint.
  End If

  Let S be the set of sh:PropertyShape instances whose sh:path ends
  with p or whose konig:formula is a path that ends with p.

  Let shMax be the maximum value of sh:maxCount over the elements of S.

  If shMax is null and owlMax is null then return null .

  If owlMax is null then
    Set owlMax = 0
  End If

  If shMax is null then
    Set shMax = 0
  End If

  If shMax > owlMax then throw an Exception.

  Return MAX(owlMax, shMax)

End Function
```

# Maximum Cardinality of an Inverse Property

The following function computes the cardinality of a directed relationship in the
opposite direction from a given property.

| Parameter | Description |
|-----------|-------------|
| p         | The property whose inverse cardinality will be returned |

```
Function inverseMaxCardinality(p)

  Let q be the inverse of p
  Let qMax = 1

  If q is not null then
    Let qMax = maxCardinality(q)
  End If

  Let S be the set of PropertyNode instances whose path ends
  with ^p or whose formula is a path that ends with ^p .

  Let shMax = 1
  If S is not empty then
    Let shMax be the maximum value of sh:maxCount over the elements of S
    (with the understanding that a null maxCount indicates an unbounded cardinality)
  End If

  return MAX(qMax, shMax)

End Function
```

# Degree of a Generalized Relationship

The following function computes the degree of a generalized relationship.

| Parameter | Description |
|-----------|-------------|
| p         | A property that describes one direction of the generalized relationship |

```
Function degreeOfRelationship(p)

  If p.relationshipDegree is not null, then
    Return p.relationshipDegree
  End If

  Let q be the inverse of p

  If q is not null, then
    If and q.relationshipDegree is not null, then
      Return p.relationshipDegree
    End If
    Let pMax = inverseMaxCardinality(q)
  Else
    Let pMax = maxCardinality(p)
  End If

  Let qMax = inverseMaxCardinality(p)

  If pMax=1 and qMax=1 then return OneToOne .

  If pMax=1 or qMax=1 then return OneToMany .

  return ManyToMany

End Function
```
