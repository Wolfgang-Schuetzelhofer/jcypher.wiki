<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/Generic Domain Model">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/JSON-Facade">Next</a></td>
  <td></td>
  <td><a href="http://wolfgang-schuetzelhofer.github.io/jcypher/toc.html">Table of Contents</a></td>
 </tr>
</table>
***
## Persisting Domain Queries
JCypher allows to persist **Domain Queries** with your domain. You can later reuse those queries by retrieving them from the db and executing them.  
As JCypher also provides a generic domain model and allows to execute generic domain queries, you can retrieve and execute stored domain queries even if you don't have access to the Java code which originally created those queries.

You can store a domain query after you have created and completely specified the query. You can store the query either before or after you have executed it. To store it you don't need to execute the query at all.

Some sample code:  
First we create a query (the code refers to the [JCypher sample](https://github.com/Wolfgang-Schuetzelhofer/jcypher_samples/wiki) project's [model](https://raw.githubusercontent.com/Wolfgang-Schuetzelhofer/jcypher_samples/master/src/main/resources/people-domain-classes.png)).
```Java
/****** Select all Persons with lastName Smith who have Addresses in Europe ****/
// create a DomainQuery object
DomainQuery q = domainAccess.createQuery();
// create a DomainObjectMatch for objects of type Person
DomainObjectMatch<Person> smithsMatch = q.createMatch(Person.class);
// define a predicate expression in form of a WHERE clause
// which constrains the set of Persons
q.WHERE(smithsMatch.atttribute("lastName")).EQUALS("Smith");
		
// create a DomainObjectMatch for objects of type Area
DomainObjectMatch<Area> europeMatch = q.createMatch(Area.class);
// constrain the set of areas
// to contain europe only
q.WHERE(europeMatch.atttribute("name")).EQUALS("Europe");
		
// collect all Areas of Smith's Addresses
DomainObjectMatch<Area> smithAreasMatch = 
   q.TRAVERSE_FROM(smithsMatch).FORTH("pointsOfContact").FORTH("area")
      .FORTH("partOf").DISTANCE(0, -1).TO(Area.class);
		
// Select from all Smiths those with Addresses in Europe
DomainObjectMatch<Person> smithsInEuropeMatch = q.SELECT_FROM(smithsMatch).ELEMENTS(
	q.WHERE(smithAreasMatch).CONTAINS(europeMatch)
);
```
***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/Generic Domain Model">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/JSON-Facade">Next</a></td>
  <td></td>
  <td><a href="http://wolfgang-schuetzelhofer.github.io/jcypher/toc.html">Table of Contents</a></td>
 </tr>
</table>