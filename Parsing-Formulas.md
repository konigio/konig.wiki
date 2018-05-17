`PropertyConstraint` objects use formulas to describe how to compute the value for a given property.

Usually, these formulas are defined by the end user via a semantic model spreadsheet.  On the other hand, there
may be times when you need to generate a formula programatically. This article explains how to parse a formula that you might have generated or received by some other means.

We assume that you have a `Graph` that contains information about the semantic model (technically the [t-box](https://en.wikipedia.org/wiki/Tbox)).  

Here's a snippet that shows how to parse a formula within the context of a given `Shape` and a given t-box `Graph`:

```java

// Create a Formula parser

SimpleLocalNameService localNameService = new SimpleLocalNameService();
localNameService.addAll(tbox);
NamespaceMap nsMap = new NamespaceMapAdapter(tbox.getNamespaceManager());
ShapePropertyOracle oracle = new ShapePropertyOracle();
	
FormulaParser parser = new FormulaParser(oracle, localNameService, nsMap);

// For a given `Shape` and a string representation of the formula, 
// you can parse the formula like this...

oracle.setShape(shape);
QuantifiedExpression e = parser.quantifiedExpression(formula);

```

Keep in mind that it is an expensive operation to create the `localNameService`.  You should create the `FormulaParser`
once and then reuse it multiple times for each formula that you are going to process -- being sure to set the `Shape`
in the oracle each time you need to produce a formula for a different `Shape`.

