<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P07_3.2 Domain Queries Collection Expressions 2">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P08 Reduce Dependencies">Next</a></td>
 </tr>
</table>
***
## Domain Queries
### Query Concatenation
Query Concatenation allows to use results of one query as starting points of other queries, thus providing to reduce complexity of single queries. <br/>With Query Concatenation you can create a `DomainObjectMatch` for a certain query based on the `DomainObjectMatch` of a previously formulated query, or you can create a `DomainObjectMatch` based on domain object(s) resulting from the previous execution of another query.
<br/>Given you have a query which matches addresses of a person 'John Smith' (see below).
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
// (j_smithMatch is constraint to match 'John Smith' only),
// navigate attribute 'pointsOfContact',
// end matching objects of type Address.
DomainObjectMatch<Address> j_smith_AddressesMatch =
   q.TRAVERSE_FROM(j_smithMatch).FORTH("addresses").TO(Address.class);
```
Then you can use the DomainObjectMatch for these addresses '`j_smith_AddressesMatch`' as starting point for a subsequent query.
```Java
// create a DomainQuery object
DomainQuery q1 = domainAccess.createQuery();
// now create a DomainObjectMatch for objects of type Address,
// which is derived from a DomainObjectMatch of the previous query
DomainObjectMatch<Address> addressesMatch =
   q1.createMatchFrom(j_smith_AddressesMatch);

// you can then go on with formulating query expressions
// using the newly created DomainObjectMatch.
```
***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P07_3.2 Domain Queries Collection Expressions 2">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P08 Reduce Dependencies">Next</a></td>
 </tr>
</table>