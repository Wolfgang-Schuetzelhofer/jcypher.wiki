<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Query DSL Expressions">Next</a></td>
 </tr>
</table>
***

## Graph Model
**JCypher** provides a generic **graph model**. The model consists of nodes, relations, and paths, together with properties, labels, and types. While simple, the model allows to easily navigate and manipulate graphs.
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
You can ask an instance of `JcQueryResult` for errors that might have been occurred during processing a query, and you can retrieve the results of the query. For the latter purpose `JcQueryResult` provides a couple of methods which return the actual result or parts of the result in form of the upper mentioned **graph model**.
<br/>These methods are all named `resultOf(...)`, take an instance of a value class (`JcNode, JcRelation, JcPath, JcNumber`, ...) as an argument, and return a list of elements of the result model (i.e. the graph model) (`GrNode, GrRelation, GrPath`, ...).
<br/>**Note:** Every argument used in a `resultOf(...)` method must have been declared in the context of the query and must have been listed in one of the RETURN clauses of the query (though using `RETURN.ALL()` you don't have to list every single return value).
```Java
JcNode actor = new JcNode("actor"); 
JcQuery query = new JcQuery(); 
query.setClauses(new IClause[] { 
   MATCH.node(actor).relation().out().type("ACTS_IN").node(), 
   RETURN.value(actor) 
}); 
JcQueryResult result = dbAccess.execute(query); 
List<GrNode> actors = result.resultOf(actor);
```
***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Query DSL Expressions">Next</a></td>
 </tr>
</table>