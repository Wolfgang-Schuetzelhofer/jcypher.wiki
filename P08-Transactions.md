<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P07_4 Domain Queries Query Concatenation">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P09 Reduce Dependencies">Next</a></td>
 </tr>
</table>
***
## Transaction Handling
By default every database action performed via JCypher, no matter if a **Domain Query** execution, the call of a unit of **DSL Expressions**, or a change of the domain model updating the database via the `IDomainAccess` interface, is performed in a discrete transaction.

Since release 2.7.0 JCypher provides a distinct transaction API. You can handcraft an arbitrary number of database actions into a single unit of work. This unit of work can then be committed or rolled back in an atomic (all or nothing) kind of way.

You start a transaction by calling `beginTX()` either on an `IDBAccess` instance (in case you work with Query DSL Expressions) or on an `IDomainAccess` instance (in case you work with complex domains or Domain Queries respectively).
```Java
// begin a transaction (a unit of work)
ITransaction tx = domainAccess.beginTX();
```
***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P07_4 Domain Queries Query Concatenation">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P09 Reduce Dependencies">Next</a></td>
 </tr>
</table>