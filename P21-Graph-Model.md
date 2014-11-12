<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Query DSL Expressions">Next</a></td>
 </tr>
</table>
***

## Graph Model
**JCypher** provides a generic graph model. The model consists of nodes, relations, and paths, together with properties, labels, and types. While simple, the model allows to easily navigate and manipulate graphs.
<br/>On one hand a graph model is created if you execute a query (a **JCypher-Query-DSL** query) against a graph database.
On the other hand you can create a graph model, starting with an empty one, completely by yourself.
<br/>In either case you can modify and navigate the model, and you can store the modified model to the database.
```Java
IDBAccess dbAccess = // create an IDBAccess
JcQuery query = // create a query

/** execute the query against a Neo4j database */
JcQueryResult result = dbAccess.execute(query);
if (result.hasErrors())
   printErrors(result);
```

***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Query DSL Expressions">Next</a></td>
 </tr>
</table>