It is customary to classify relationships according to the following possible cardinalities (also known as relationship degrees):

- one-to-one
- one-to-many
- many-to-many

We could, of course, add many-to-one, but in that case you could just reverse the 
direction of the relationship to get a one-to-many relationship.  It's the same 
relationship, just from a different perspective.

For purposes of this article, we use the term `directed property` to mean a relationship expressed in one direction,
and the term `generalized relationship` to mean an abstraction of the relation without regard to the
direction in which it is expressed.

# Maximum Cardinality of a directed property

The cardinality of a directed property is the maximum number of values that the property can have.
The following algorithm computes the cardinality of a directed property.

| Parameter | Description |
|-----------|-------------|
| p         | The property whose maximum cardinality is to be computed |


```
Function directPropertyCardinality(p)

  Initialize owlMax = 0 .

  If the domain of p has an owl:maxCardinality constraint on p, then 
    let owlMax be the value given by that constraint.

  Let S be the set of sh:PropertyShape instances whose sh:path ends 
  with p or whose konig:formula is a path that ends with p.

  Let shMax be the maximum value of sh:maxCount over the elements of S.

  If shMax > owlMax, then throw an Exception.

  Return MAX(owlMax, shMax)

End Function
```




