Object identity is a subtle concept.

Consider, for a moment, how identity is handled in Java.  For the purposes of this discussion, 
consider the `Person` class defined below.

```java
class Person {
  String givenName;
  String familyName;
}
```

If `a` and `b` are variables of type `Person`, you can test whether they reference the same object like this:

```java
if (a == b) {
   System.out.println("The Person objects are the same");
} else {
   System.out.println("The Person objects are different");
}
```
Notice that there is no property that identifies the objects.  As shown above, the Person class defines
only two properties (`givenName` and `familyName`).  Nevertheless, each Person object has a
distinct identity.  In Java, the identity of an object is tied to its address in memory which is known to the
JVM but hidden from the programmer.

In the semantic web, the IRI that identifies an object serves the same function.  It is the address of the object,
not a property of the object.  However, in this case, the address is not hidden from view.
Even though the address is publicly visible, we should not think of it as a property.  The address serves a special function;  it is a handle used to reference the object.

To continue the Java example, let's enrich the `Person` class by adding a reference to the person's mother:

```java

class Person {
  String givenName;
  String familyName;
  Person mother;
}
```

In this example, we have an object reference through a field named `mother`. 

You can use it like this...

```java
  Person alice = new Person();
  alice.givenName = "Alice";
  alice.familyName = "Jones";

  Person bob = new Person();
  bob.givenName = "Bob";
  bob.familyName = "Jones";
  bob.mother = alice;
```
The field `bob.mother` stores a pointer to the memory location of the `alice` object.

We can do a similar thing in the semantic web, but we use the person's IRI address as a reference like this:

```
@prefix schema: <http://schema.org/> .
@prefix bio: <http://purl.org/vocab/bio/0.1/> .

<http://example.com/alice> a schema:Person ;
   schema:givenName "Alice" ;
   schema:familyName "Jones" .

<http://example.com/bob> a schema:Person ;
   schema:givenName "Bob" ;
   schema:familyName "Jones" ;
   bio:mother <http://example.com/alice> .
```

We could, of course, turn the address of an object into a property, like this:

```
<http://example.com/alice> a schema:Person ;
   konig:id <http://example.com/alice> ;
   schema:givenName "Alice" ;
   schema:familyName "Jones" .

```

But that would be redundant.  In the semantic web, information is encoded in triples of the form:

```
   subject predicate object .
```

By definition, we are saying that the predicate `konig:id` always follows
the pattern:

```
   ?x konig:id ?x
```

It's rather silly to define a property where the *subject* and *object* are always the same because we don't get any new information.

Nevertheless, the `konig:id` predicate does come in handy.  There are times when we want to treat the
address of an object like a property.  Suppose, for example, that we need to store objects in an RDBMS table. 
We need a column that holds the object identity.  Through this lens, the object's address looks very much 
like a property.

Similarly, if we want to move seamlessly between the semantic web and Java, we need to treat the object's web 
address as a property as shown below.

```java
class Person {
  URI id;
  String givenName;
  String familyName;
  Person mother;
}
```

But *logically* it is not a property of the object.

For cases where we treat the object's address as a property it is convenient to have a predicate
like `konig:id`.  But we need to understand that it's really a pseudo-property.  We are treating the
address like a property only for convenience.  It's true purpose, however, is to serve as a handle for object
reference.  It does not convey important information about the object itself.









