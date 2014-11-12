<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Query DSL Expressions">Next</a></td>
 </tr>
</table>

***

## Accessing Graph Databases
**JCypher** provides database access in a uniform way to remote as well as to embedded graph databases (including in-memory databases).
If you access graph databases at a 'low' level of abstraction, you work against a slim Interface: `IDBaccess`.
Most importantly, `IDBAccess` provides to execute **Query-DSL-Expressions** against a graph database.
You create instances of `IDBAccess` by means of the factory class `DBAccessFactory`. When creating an `IDBAccess` instance, you specify how to access the database (REMOTE, EMBEDDED, IN_MEMORY),
and you specify which database to access (the location of the database) by means of a set of properties.
The root package for database access related classes (at this level of abstraction) is `iot.jcypher.database`.
***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Query DSL Expressions">Next</a></td>
 </tr>
</table>
