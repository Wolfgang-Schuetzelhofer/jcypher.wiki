<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P07_2 Domain Queries Traversal Expressions">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P08 Reduce Dependencies">Next</a></td>
 </tr>
</table>
***
## Domain Queries
### Collection Expressions
Collection expressions provide advanced operations on sets of domain objects. These operations are: **SELECT**, **REJECT**, and **COLLECT**. Each of these operations starts with a **source set** (i.e. a `DomainObjectMatch` which represents a set of domain objects). Each of these operations produces a **result set** (another `DomainObjectMatch` representing a set of domain obects). The result set is produced out of the source set.
### SELECT
A select expression produces a result set by selecting elements from its source set. The resulting `DomainObjectMatch` will always be of the same type as the source `DomainObjectMatch`.
```Java
DomainObjectMatch<Person> allPersons = q.createMatch(Person.class);

// Select from all persons
DomainObjectMatch<Person> selectedPersons =
   q.SELECT_FROM(allPersons).ELEMENTS(
      // predicate expressions specify the selection
      q.WHERE(allPersons.atttribute("lastName")).EQUALS("Smith"),
      q.WHERE(allPersons.atttribute("firstName")).EQUALS("John")
   );
		
// execute the query
DomainQueryResult result = q.execute();
// retrieve the list of matching domain objects
List<Person> selectedPersonsList = result.resultOf(selectedPersons);
```
Predicate expressions within the ELEMENTS part of the SELECT clause specify the selection. Like with any predicate expressions, consecutive ones are 'AND-ed' by default. To 'OR' them, you have to explicitly separate them by an `OR()` statement. BR_OPEN and BR_CLOSE can be used to nest blocks of predicate expressions.
<br/>**Important:** Predicate expressions within a SELECT clause must be specified either on the `DomainObjectMatch` which specifies the source set (see code snippet above), or on a `DomainObjectMatch` which was directly derived from that one by means of a traversal expression. Of course any combination of those expressions is possible as well.

The next snippet demonstrates how to specify selection by expressing a constraint on a derived set.
<br/>Imagine you want to select all persons who live on 'Market Street'.
```Java
// create a DomainQuery object
DomainQuery q = domainAccess.createQuery();
// Create a DomainObjectMatch for objects of type Person.
// By default it will match all persons
DomainObjectMatch<Person> personMatch = q.createMatch(Person.class);
		
// select all person's addresses by means
// of a traversal expression
DomainObjectMatch<Address> addressMatch =
   q.TRAVERSE_FROM(personMatch).FORTH("addresses").TO(Address.class);

// Select from all persons
// those that live on market street
DomainObjectMatch<Person> onMarketStreetMatch =
   q.SELECT_FROM(personMatch).ELEMENTS(
      q.WHERE(addressMatch.atttribute("street")).EQUALS("Market Street")
   );
		
// execute the query
DomainQueryResult result = q.execute();
// retrieve the list of matching domain objects
List<Person> onMarketStreet = result.resultOf(onMarketStreetMatch);
```
The traversal expression can be arbitrarily complex.
<br/>CONTAINS and COUNT are two operations of predicate expressions which are specifically designed for use in collection expressions. (In fact their usage is only valid within collection expressions). They serve to specify constraints on derived sets (derived by traversal expression).
***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P07_2 Domain Queries Traversal Expressions">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P08 Reduce Dependencies">Next</a></td>
 </tr>
</table>