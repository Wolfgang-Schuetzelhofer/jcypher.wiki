<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P09 Transactions">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P11 Reduce Dependencies">Next</a></td>
  <td></td>
  <td><a href="http://wolfgang-schuetzelhofer.github.io/jcypher/toc.html">Table of Contents</a></td>
 </tr>
</table>
***
## Concurrency Support (will be released with JCypher 3.1.0)
### Consistency on Writing Data
When multiple clients access a database concurrently, you need mechanisms to ensure data consistency.
When multiple clients try to concurrently write data to the database, you have to avoid that inconsistent data are being stored in the database.
<br/>In order to ascertain consistent data in the graph database, JCypher provides a mechanism called **optimistic locking**.
<br/>How does it work?
Imagine you have two database clients.
Client 1 reads data from the db, client 2 reads data from the db.
Next client 1 modifies data in the db and after that client 2 tries to modify the same data.
JCypher, by means of optimistic locking, will detect the conflict and will avoid that client 2 stores the data and possibly leaves inconsistent data in the database.
Instead client two will return an error (an optimistic locking error).
Internally JCypher uses version information on every node and relation to provide optimistic locking.

By default, optimistic locking is switched off. You can activate optimistic locking by setting a locking strategy on either an `IDomainAccess` (or an `IGenericDomainAccess`) when working with complex domain models, or on a `Graph` (`iot.jcypher.graph.Graph`), when working at the level of the generic graph model respectively.
```Java
IDomainAccess da = DomainAccessFactory
   .createDomainAccess(dbAccess,domainName)
      .setLockingStrategy(Locking.OPTIMISTIC);

IGenericDomainAccess gda = DomainAccessFactory
   .createGenericDomainAccess(dbAccess, domainName)
      .setLockingStrategy(Locking.OPTIMISTIC);

Graph g = Graph.create(dbAccess)
   .setLockingStrategy(Locking.OPTIMISTIC)
```
### Currentness on Reading Data
If you read data by performing a domain query against a graph database, in the time between creating an IDomainAccess (or an IGenericDomainAccess) and between performing the query, another client may not only have modified the data you are querying (which is no real issue for data currentness), but it may have changed (extended) the underlying domain model (e.g. by storing instances of a domain class which had not been stored before). Note: The meta information, i.e. the information about the stored domain model, is expanded dynamically as new domain objects are persisted.
<br/>In the latter case mentioned above, the query to be performed is not complete with respect to the changed domain model, and hence will not produce the correct result.

In such a case, JCypher will detect the domain model change, re-create the domain query based on the changed model, and perform the now corrected query in order to retrieve current data from the graph database.
<br/>**Note:** Currentness on reading data is provided independently of the selected locking strategy. The selected locking strategy only influences consistency of data when writing to the db.
***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P09 Transactions">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P11 Reduce Dependencies">Next</a></td>
  <td></td>
  <td><a href="http://wolfgang-schuetzelhofer.github.io/jcypher/toc.html">Table of Contents</a></td>
 </tr>
</table>