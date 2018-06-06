It is customary to classify relationships according to the following possible degrees (also known as relationship cardinality):

- one-to-one
- one-to-many
- many-to-many

Notice that we do not include *many-to-one* in this list.  That's because the degree of a relationship
is defined without regard to the direction of the relationship.  Any relationship of degree *many-to-one* can
be viewed as *one-to-many* from the other direction.

For purposes of this article, we use the term *directed property* to mean a relationship expressed in one direction,
and the term *generalized relationship* to mean an abstraction of the relation without regard to the
direction in which it is expressed.

The degree of a relationship is defined with respect to the generalized relationship -- not a directed property.

# Vocabulary for Relationship Degree

The Konig ontology defines the following terms.

| Term | Description |
|------|-------------|
| `konig:relationshipDegree` | A property whose domain is an RDF Property and whose value is a member of the `konig:RelationshipDegree` enumeration. |
| `konig:RelationshipDegree` | An enumeration class consisting of the following members: <br/> &bull; `konig:OneToOne` <br/> &bull; `konig:OneToMany` <br/> &bull; `konig:ManyToMany` |
| `konig:OneToOne` | The `RelationshipDegree` that signifies a *one-to-one* relationship |
| `konig:OneToMany` | The `RelationshipDegree` that signifies a *one-to-many* relationship |
| `konig:ManyToMany` | The `RelationshipDegree` that signifies a *many-to-many* relationship |

# Maximum Cardinality of a directed property

The maximum cardinality of a directed property is the maximum number of values that the property can have. 
An undefined (null) value for the maximum cardinality signifies that there is no upper bound on the number
of values that are permitted.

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

