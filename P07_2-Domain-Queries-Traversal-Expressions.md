<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P07_1 Domain Queries Predicate Expressions">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P08 Reduce Dependencies">Next</a></td>
 </tr>
</table>
***
## Domain Queries
### Traversal Expressions
Traversal expressions provide a means to navigate the graph of domain objects. Traversal expressions start with a `DomainObjectMatch` which identifies a set of domain objects. These objects serve as root elements of paths through the object graph which are defined by the traversal expression.
<br/>Traversal expressions produce another `DomainObjectMatch`. It yields a set of domain objects which are the endpoints of the specified paths.

Given, that an object of type `Person` has an attribute `addresses` which references a list of objects of type `Address`, then you can formulate the following traversal expression in order to retrieve these addresses.
```Java
// create a DomainQuery object
DomainQuery q = domainAccess.createQuery();
// create a DomainObjectMatch for objects of type Person
DomainObjectMatch<Person> j_smithMatch = q.createMatch(Person.class);

// Constrain the set of Persons to contain
// 'John Smith' only
q.WHERE(j_smithMatch.atttribute("lastName")).EQUALS("Smith");
q.WHERE(j_smithMatch.atttribute("firstName")).EQUALS("John");
		
// Traverse forward, start with 'John Smith'
// navigate attribute 'addresses',
// end matching objects of type Address.
DomainObjectMatch<Address> j_smith_AddressesMatch =
   q.TRAVERSE_FROM(j_smithMatch).FORTH("addresses").TO(Address.class);
		
// execute the query
DomainQueryResult result = q.execute();

// retrieve the list of matching domain objects
// (i.e. all addresses of 'John Smith')
List<Address> j_smith_Addresses = result.resultOf(j_smith_AddressesMatch);
```
You can specifiy longer traversal paths. Imagine that objects of type `Address` reference objects of type `Area` (representing e.g. cities, districts, countries, continents, ...) via attribute `area`. Then you can formulate:
```Java
// A set of Persons containing
// 'John Smith' only - see query above
DomainObjectMatch<Person> j_smithMatch ...

// Start with the set containing 'John Smith',
// navigate forward via attribute 'addresses'
// navigate forward via attribute 'area',
// end matching objects of type Area
// (these are the immediate areas referenced by addresses
// e.g. cities, urban districts, villages, ...).
DomainObjectMatch<Area> immediateAreasMatch =
   q.TRAVERSE_FROM(j_smithMatch).FORTH("addresses")
      .FORTH("area").TO(Area.class);
```
***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P07_1 Domain Queries Predicate Expressions">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P08 Reduce Dependencies">Next</a></td>
 </tr>
</table>