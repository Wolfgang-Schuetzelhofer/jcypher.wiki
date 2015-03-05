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
### Select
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
<br/>**Important:** Predicate expressions within a SELECT clause must be specified either on the `DomainObjectMatch` which specifies the source set, or on a `DomainObjectMatch` which was directly derived from that one by means of a traversal expression. Of course any combination of those expresions is possible as well.
***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P07_2 Domain Queries Traversal Expressions">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P08 Reduce Dependencies">Next</a></td>
 </tr>
</table>