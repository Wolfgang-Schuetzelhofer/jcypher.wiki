<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Query DSL Expressions">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P4 Code Snippets">Next</a></td>
 </tr>
</table>
***
## Package Structure
This section briefly describes the Java package and code structure of JCypher. The JCypher root package is `iot.jcypher`.

**Constructing JCypher Queries (Query DSL)**
<br/>The root package where you find all query related code 'query-root' is `iot.jcypher.query`. There you find a sub package `iot.jcypher.query.values` containing code which handles values and value expressions (layer 0 expressions). Primitive values are implemented by classes `JcString`, `JcNumber`, ... and complex values are implemented by classes `JcNode`, `JcRelation`, `JcPath`.
<br/>A value expression is constructed starting with an instance of a value class. Value classes implement methods which can be concatenated in order to formulate value expressions.
```Java
//Note: Constructors of value classes take a string argument
//which represents an identifier.
JcNode a = new JcNode("a");
JcNode b = new JcNode("b"); //then
a.stringProperty("name").concat("<->").concat(b.stringProperty("name"));
//is a value expression which concatenates the "name" properties of two
//nodes with a string constant. This maps to the Cypher expression:
a.name + '<->' + b.name`
```
As sub packages of the 'query-root' you find `iot.jcypher.query.api` and `iot.jcypher.query.ast`. The first one handles the API aspect of graph expressions (layer 1 expressions). It contains classes which implement the fluent API used to create graph expressions.
<br/>The second one contains code that is used in the background to construct the AST (Abstract Syntax Tree), which is the actual model of the expressions. Code that processes JCypher expressions, such as the mapper to Cypher, works upon this model.
<br/>You start formulating graph expressions in one of two possible ways:
<br/>Either you start with a **clause factory class**:
```Java
MATCH.node(director).property("name")
   .value("Oliver Stone").relation().node(movie)
```
Or you start with an **expression factory class** (Class **C** below):
```Java
WHERE.valueOf(persons.property("name"))
   .IN(C.COLLECT().property("name").from(friends))
```
That's the case when graph expressions are combined (one graph expression contains another graph expression of different type). In the example above a predicate expression contains a collection expression. The factory class for collection expressions is **C**.

This leads us to two more packages which can be found as sub packages of `iot.jcypher.query.factories`. Package `iot.jcypher.query.factories.clause` contains the clause factory classes (`MATCH`, `WHERE`, `RETURN`, `WITH`, ...). Package `iot.jcypher.query.factories.xpression` contains the expression factory classes (`C` .. for collections, `P` .. for predicates, ...).
<br/>Class `JC` in package `iot.jcypher.query.factories' serves as a factory class for expressions that have not (yet) found a more suitable factory. E.g. `JC.timeStamp()`.

In the 'query-root' package you find class `JcQuery`. A JCypher query which serves as a container for clauses and which represents a JCypher expression at the topmost expression layer (layer 3), is constructed as an instance of `JcQuery`.
```Java
JcNode shakespeare = new JcNode("shakespeare");
JcNode playCaesar = new JcNode("playCaesar");
// construct the query
JcQuery query = new JcQuery();
query.setClauses(new IClause[] {
   CREATE.node(shakespeare).property("lastname").value("Shakespeare"),
   CREATE.node(playCaesar).property("title").value("Julius Caesar")
});
```
Another important class you find in the 'query-root' package is `CypherWriter`. That class together with its inner classes performs the mapping of JCypher to Cypher expressions.

Also in package 'query-root' you find class `JSONWriter`, which performs the mapping of JCypher Queries to JSON.

**Samples and Code Snippets**
<br/>Are to be found in a separate project: [jcypher_samples](https://github.com/Wolfgang-Schuetzelhofer/jcypher_samples).
<br/>There in the package `iot.jcypher.samples` you currently find two classes:
<br/>-`ShakespeareGraph`. It contains JCypher expressions for constructing and querying the 'Shakespeare Graph'. It is based on the 'Shakespeare Graph' which is a sample provided in the book 'Graph Databases' by Ian Robinson, Jim Webber, and Emil Eifrem.
<br/>-`MovieDatabase`. A sample constructing and querying the 'Movie Database'. It is based on the 'Movie Database' sample, provided in the Neo4j Manual in the Tutorials section. More samples will follow in the future.
<br/>The package `iot.jcypher.snippets` contains a couple of classes providing code snippets about using JCypher.

**Accessing Neo4j Databases**
<br/>In the 'database-root' package `iot.jcypher.database` you find the code handling Neo4j database access.
<br/>`IDBAccess` defines a really simple interface which you use in order to execute queries against a Neo4j database.
<br><b>Note:</b> You access Neo4j databases in a uniform way, no matter if you access a remote database (via REST), an embedded database, or an in-memory database. The only difference is in the initialization part.
<br/>`DBAccessFactory` is a factory class which serves to create instances of `IDBAccess`. You find a single factory method: `DBAccessFactory.createDBAccess(DBType dbType, Properties properties)`. Parameter `dbType` is an enumeration which defines the type of database connection you want to use. Possible values: `DBType.REMOTE, DBType.EMBEDDED, DBType.IN_MEMORY`.
<br/>Parameter `properties` holds properties needed to configure the database connection. Each type of connection (REMOTE, EMBEDDED, IN_MEMORY) needs different configuration properties. Which properties are required and which are optional for each type of database connection is described in class `DBProperties`.
<br/>The sub packages `iot.jcypher.database.embedded`, `iot.jcypher.database.remote`, and `iot.jcypher.database.internal` contain classes which actually implement the different types of database connection.

**Query Result (& Graph Model)**
<br/>The class `JcQueryResult` is placed in the `query-root` package `iot.jcypher.query` just like `JcQuery` is, because these classes are among the main entry classes to the JCypher-Query-DSL API. A `JcQueryResult` object is returned from the call to `IDBAccess.execute(JcQuery query)`. You can ask `JcQueryResult` for errors that might have been occurred during processing a query, and you can retrieve the results of the query. For the latter purpose `JcQueryResult` provides a couple of methods which return the actual result or parts of the result in form of a **graph model**.
<br/>These methods are all named `resultOf(...)`, take an instance of a value class (`JcNode, JcRelation, JcPath, JcNumber`, ...) as an argument, and return a list of elements of the result model (i.e. the graph model) (`GrNode, GrRelation, GrPath`, ...).
<br/><b>Note:</b> Every argument used in a `resultOf(...)` method must have been declared in the context of the query and must have been specified in one of the RETURN clauses of the query.
<br/>* Example:
<br/>`JcNode n = new JcNode("n");`
<br/>`JcQuery query = new JcQuery();`
<br/>`query.setClauses(new IClause[] {`
<br/>&nbsp;&nbsp;&nbsp;`MATCH.node(n).relation().out().type("ACTS_IN").node(),`
<br/>&nbsp;&nbsp;&nbsp;`RETURN.value(n)`
<br/>});
<br/>`JcQueryResult result = dbAccess.execute(query);`
<br/>`List<GrNode> actors = result.resultOf(n);`

Elements of the graph model are found in package `iot.jcypher.graph`. These are: `GrNode, GrRelation, GrPath, GrProperty, GrLabel`. Elements of the graph model returned by a query can be modified (i.e. labels and properties can be added or removed from nodes or relations, properties can be modified). Class `Graph` builds the container for graph elements. You can retrieve an instance of `Graph` either from a `GrNode` or a `GrRelation` or from the `JcQueryResult` by calling method `getGraph()`. Or you can create a new empty graph by calling the static method `Graph.create(dbAccess)`; dbAccess must be an instance of `IDBAccess`, defining the database to work with. If you have retrieved an instance of class `Graph`, you can use it to create new nodes and/or relations, and you can use it to update the underlying database with changes made on the graph model.
<br>If you are interested in the Json result of a query, you can retrieve the `JsonObject` representing the result by calling `getJsonResult()` on the `JcQueryResult`. In addition you can use `iot.jcypher.util.Util.writePretty(JsonObject jsonObject)` to print a JSON representation in a pretty format.
***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Query DSL Expressions">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P4 Code Snippets">Next</a></td>
 </tr>
</table>