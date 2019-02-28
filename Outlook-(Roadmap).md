<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/Reduce Dependencies">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/Future-Zone">Next</a></td>
  <td></td>
  <td><a href="http://wolfgang-schuetzelhofer.github.io/jcypher/toc.html">Table of Contents</a></td>
 </tr>
</table>

***
## Outlook (Roadmap)
Note: The comments on future releases only contain the added features with respect to the previous release (not a complete description of the release contents).
<table style="width: 100%">
 <tr>
  <td width="150px" valign="top"><i>PRESENT</i></td>
  <td width="100px" valign="top">Release 4.2.0</td>
  <td><b>Features:</b>
<br/>- Access to Neo4j databases
<br/>You can access Neo4j databases in a uniform way, no matter if you access a remote database, an embedded database, or an in-memory database, the only difference is in the initialization part.
<br/>- Query-DSL
<br/>Fluent API to formulate JCypher expressions in order to query a Neo4J database.
<br/>- A Generic Graph Model which is easily navigable and modifyable.
<br/>- Mapping of complex business domains to domain graphs.
<br/>- Domain Queries Part 1 - Predicate Expressions
<br/>Domain Queries provide the power and expressiveness of queries on a graph database, while being formulated on domain objects or on types of domain objects respectively.
<br/>- Domain Queries Part 2 - Traversal Expressions.
<br/>- Domain Queries Part 3 - Collection Expressions (SELECT, REJECT, COLLECT, UNION, INTERSECTION).
<br/>- Improved support for multiple domains in a single database.
<br/>- Domain Query Concatenation.
<br/>- Basic authentication and authorization.
<br/>- Transaction API.
<br/>- Generic Domain Model.
<br/>- Concurrency support for multi client access to the graph database - optimistic locking.
<br/>- Concurrency support - thread-safe invocation of 'IDomainAccess' and domain queries.
<br/>- JSON Facade in preparation to access JCypher features from other, possibly remote, systems.
<br/>- Store domain queries with the domain.
<br/>- Use parameters with Query DSL Expressions.
<br/>- Support for Neo4J 3.0.X including the BOLT protocol.
<br/>- Some improvements like simple construction of literal lists.
<br/>- Code compatibility with Java 1.7 (JCypher since 3.5.0 however is built for Java 1.8. This is required, so that JCypher- embedded and- in-memory db access works with Neo4J 3.0.x ).
<br/>- Support for extended Authentication according to Neo4J's Bolt Driver specification.
<br/>- Registration of shutdown hooks on IDBAccess instances is made optional.
<br/>- Public constructors for IDBAccess implementations allow more flexible configurations.
<br/>- Set the planner strategy globally or individually on a per query basis.
<br/>- Support for Neo4J 3.4.1
<br/>- Fix for minHops(0)
<br/>- Collections in the Query API are aware of their component type. This allows expressions like: <b>WHERE.valueOf(path.relations().last().type()).EQUALS("Some_Type")</b> or: <b>WHERE.has(path.nodes().head().label("Some_Label"))</b>
<br/>- Support for Neo4J 3.5.x
</td>
 </tr>
</table>
<table style="width: 100%">
 <tr>
  <td><a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/releases">download release</a></td>
  <td><a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/tree/4.2.0">repository release tag</a>    </td>
  <td><a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher">master (trunk)</a></td>
 </tr>
</table>

***
<table style="width: 100%">
<tr>
  <td width="150px" valign="top"><i>FUTURE</i></td>
  <td width="100px">Release 4.3.0</td>
  <td>- Support of new Neo4j release(s).
  </td>
</tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 4.X.0</td>
  <td>- New features as required from developing new scenarios.
<br/>- Improvement of non-functional aspects (concurrency, performance, scalability, ...)
</td>
 </tr>
</table>

***
<table style="width: 100%">
<tr>
  <td width="150px" valign="top"><i>PAST</i></td>
  <td width="100px">Release 4.1.1</td>
  <td>Features:
<br/>- All features of Release 4.1.0 plus
<br/>- Fix for issue with labels retrieval when using AbstractEmbeddedDBAccess and forcing PlannerStrategy.COST.
</td>
</tr>
<tr>
  <td width="150px" valign="top"></td>
  <td width="100px">Release 4.1.0</td>
  <td>Features:
<br/>- All features of Release 4.0.1 plus
<br/>- Collections in the Query API are aware of their component type. This allows expressions like: <b>WHERE.valueOf(path.relations().last().type()).EQUALS("Some_Type")</b> or: <b>WHERE.has(path.nodes().head().label("Some_Label"))</b>
<br/>Please see also <a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/release_notes.md">release notes</a>
</td>
</tr>
<tr>
  <td width="150px" valign="top"></td>
  <td width="100px">Release 4.0.1</td>
  <td>Features:
<br/>- All features of Release 4.0.0 plus
<br/>- Fix for minHops(0)
<br/>Please see also <a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/release_notes.md">release notes</a>
</td>
</tr>
<tr>
  <td width="150px" valign="top"></td>
  <td width="100px">Release 4.0.0</td>
  <td>Features:
<br/>- All features of Release 3.9.0 plus
<br/>- Support for Neo4J 3.4.1
<br/>Please see also <a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/release_notes.md">release notes</a>
</td>
</tr>
<tr>
  <td width="150px" valign="top"></td>
  <td width="100px">Release 3.9.0</td>
  <td>Features:
<br/>- All features of Release 3.8.0 plus
<br/>- Support for Neo4J 3.3.1
<br/>- Set the planner strategy globally or individually on a per query basis.
<br/>Please see also <a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/release_notes.md">release notes</a>
</td>
</tr>
<tr>
  <td width="150px" valign="top"></td>
  <td width="100px">Release 3.8.0</td>
  <td>Features:
<br/>- All features of Release 3.7.0 plus
<br/>- Support for Neo4J 3.2.2
<br/>- Registration of shutdown hooks on IDBAccess instances is made optional.
<br/>- Public constructors for IDBAccess implementations allow more flexible configurations.
<br/>Please see also <a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/release_notes.md">release notes</a>
</td>
</tr>
<tr>
  <td width="150px" valign="top"></td>
  <td width="100px">Release 3.7.0</td>
  <td>Features:
<br/>- All features of Release 3.6.0 plus
<br/>- Support for Neo4J 3.1.1
<br/>- Support for extended Authentication according to Neo4J's Bolt Driver specification.
<br/>Please see also <a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/release_notes.md">release notes</a>
</td>
</tr>
<tr>
  <td width="150px" valign="top"></td>
  <td width="100px">Release 3.6.0</td>
  <td>Features:
<br/>- All features of Release 3.5.0 plus
<br/>- Some improvements like simple construction of literal lists.
<br/>- Code compatibility with Java 1.7 (JCypher since 3.5.0 however is built for Java 1.8. This is required, so that JCypher- embedded and- in-memory db access works with Neo4J 3.0.x and upward ).
<br/>Please see also <a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/release_notes.md">release notes</a>
</td>
</tr>
<tr>
  <td width="150px" valign="top"></td>
  <td width="100px">Release 3.5.0</td>
  <td>Features:
<br/>- All features of Release 3.4.1 plus Support for Neo4J 3.0.X including the BOLT protocol.
<br/>Please see also <a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/release_notes.md">release notes</a>
</td>
</tr>
<tr>
  <td width="150px" valign="top"></td>
  <td width="100px">Release 3.4.1</td>
  <td>Features:
<br/>- All features of Release 3.4.0 plus fix for JC.coalesce().
<br/>Please see also <a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/release_notes.md">release notes</a>
</td>
</tr>
<tr>
  <td width="150px" valign="top"></td>
  <td width="100px">Release 3.4.0</td>
  <td>Features:
<br/>- All features of Release 3.4.0-M01 plus Store / retrieve Domain Queries to / from the graph db.
<br/>- JcQueryParameter to be used with Query DSL expressions. Please see also <a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/release_notes.md">release notes</a>
</td>
</tr>
<tr>
  <td width="150px" valign="top"></td>
  <td width="100px">Release 3.4.0-M01</td>
  <td>Features:
<br/>- All features of Release 3.3.1 plus extensions to the Query-DSL API. Please see <a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/release_notes.md">release notes</a>
</td>
</tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 3.3.1</td>
  <td>Features:
<br/>- All features of Release 3.3.0 plus fixes. Please see <a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/release_notes.md">release notes</a>
</td>
</tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 3.3.0</td>
  <td>Features:
<br/>- All features of Release 3.2.1 plus JSON Facade in preparation to access JCypher features from other, possibly remote, systems.
</td>
</tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 3.2.1</td>
  <td>Features:
<br/>- All features of Release 3.2.0 plus Fix: NullpointerException in ResultHandler in certain query scenarios.
</td>
</tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 3.2.0</td>
  <td>Features:
<br/>- All features of Release 3.1.0 plus Concurrency support - thread-safe invocation of 'IDomainAccess' and domain queries, support for Neo4j 2.3.1.
</td>
</tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 3.1.0</td>
  <td>Features:
<br/>- All features of Release 3.0.0 plus Concurrency support - multi client access to the database, optimistic locking
</td>
</tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 3.0.0</td>
  <td>Features:
<br/>- All features of Release 2.7.1 plus Generic Domain Model. Please see <a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/release_notes.md">release notes</a>
</td>
</tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 2.7.1</td>
  <td>Features:
<br/>- All features of Release 2.7.0 plus bug fixes.
</td>
</tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 2.7.0</td>
  <td>Features:
<br/>- All features of Release 2.6.0 plus Transaction API.
</td>
</tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 2.6.0</td>
  <td>Features:
<br/>- All features of Release 2.5.0 plus support for Neo4j 2.2.2 including basic authentication and authorization.
</td>
</tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 2.5.0</td>
  <td>Features:
<br/>- All features of Release 2.4.0 plus Domain Query Concatenation.
</td>
</tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 2.4.0</td>
  <td>Features:
<br/>- All features of Release 2.3.0 plus Collection Expressions (UNION, INTERSECTION)
<br/>- and improved support for multiple domains in a single database.
</td>
</tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 2.3.0</td>
  <td>Features:
<br/>- All features of Release 2.2.0 plus Collection Expressions (SELECT, REJECT, COLLECT)
</td>
</tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 2.2.0</td>
  <td>Features:
<br/>- Access to Neo4j databases
<br/>You can access Neo4j databases in a uniform way, no matter if you access a remote database, an embedded database, or an in-memory database, the only difference is in the initialization part.
<br/>- Query-DSL
<br/>Fluent API to formulate JCypher expressions in order to query a Neo4J database.
<br/>- A Generic Graph Model which is easily navigable and modifyable.
<br/>- Mapping of complex business domains to domain graphs.
<br/>- Domain Queries Part 1 - Predicate Expressions
<br/>Domain Queries provide the power and expressiveness of queries on a graph database, while being formulated on domain objects or on types of domain objects respectively.
<br/>- Domain Queries Part 2 - Traversal Expressions.
</td>
 </tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 2.1.0</td>
  <td>Features:
<br/>- Access to Neo4j databases
<br/>You can access Neo4j databases in a uniform way, no matter if you access a remote database, an embedded database, or an in-memory database, the only difference is in the initialization part.
<br/>- Query-DSL
<br/>Fluent API to formulate JCypher expressions in order to query a Neo4J database.
<br/>- A Generic Graph Model which is easily navigable and modifyable.
<br/>- Mapping of complex business domains to domain graphs.
<br/>- Domain Queries Part 1 - Predicate Expressions
<br/>Domain Queries provide the power and expressiveness of queries on a graph database, while being formulated on domain objects or on types of domain objects respectively.
</td>
 </tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 2.0.0</td>
  <td>Features:
<br/>- Access to Neo4j databases
<br/>You can access Neo4j databases in a uniform way, no matter if you access a remote database, an embedded database, or an in-memory database, the only difference is in the initialization part.
<br/>- Query-DSL
<br/>Fluent API to formulate JCypher expressions in order to query a Neo4J database.
<br/>- A Generic Graph Model which is easily navigable and modifyable.
<br/>- Mapping of complex business domains to domain graphs.
</td>
 </tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 1.0.0</td>
  <td>Features:
<br/>- Fluent API to formulate JCypher expressions in order to query a Neo4J database.
<br/>- Mapper from JCypher to Cypher.
<br/>- Mapper to JSON.
<br/>Includes automatic extraction of parameters (literals are automatically detected and wherever possible replaced with parameters in order to speed up queries in repeated scenarios)
<br/>- Access to Neo4j databases.
<br/>You can access Neo4j databases in a uniform way, no matter if you access a remote database, an embedded database, or an in-memory database.
<br/>- A Graph Model as Query Result Model
<br/>Queries against the database result in an easily navigable and modifyable graph model.
</td>
 </tr>
<tr>
  <td width="150px"></td>
  <td width="100px">Release 0.4.0</td>
  <td>Features:
<br/>- Fluent API to formulate JCypher expressions.
<br/>- Mapper from JCypher to Cypher.
<br/>- Mapper to JSON.
<br/>Includes automatic extraction of parameters (literals are automatically detected and wherever possible replaced with parameters in order to speed up queries in repeated scenarios)
<br/>- Access to Neo4j databases.
<br/>You can access Neo4j databases in a uniform way, no matter if you access a remote database, an embedded database, or an in-memory database.</td>
 </tr>
 <tr>
  <td></td>
  <td>Release 0.3.0</td>
  <td>Features:
<br/>- Fluent API to formulate JCypher expressions;
<br/>- Mapper from JCypher to Cypher.
<br/>- Mapper to JSON. 
<br/>Includes automatic extraction of parameters (literals are automatically detected and wherever possible replaced with parameters in order to speed up queries in repeated scenarios)</td>
 </tr>
<tr>
  <td></td>
  <td>Release 0.2.0</td>
  <td>Features:
  <br/>- Fluent API to formulate JCypher expressions (completed the implementation of Cypher expressions in   JCypher);
  <br/>- Mapper from JCypher to Cypher.</td>
 </tr>
 <tr>
  <td></td>
  <td>Release 0.0.1</td>
  <td>Contains: Code to formulate JCypher expressions
<br/>(incomplete -> not all Cypher expressions implemented yet); Mapper from JCypher to Cypher</td>
 </tr>
 <tr>
  <td></td>
  <td>0.0.1-SNAPSHOT</td>
  <td>Initial Contribution: Code to formulate JCypher expressions (incomplete -> not all Cypher expressions implemented yet); Mapper from JCypher to Cypher</td>
 </tr>
</table>

***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/Reduce Dependencies">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/Future-Zone">Next</a></td>
  <td></td>
  <td><a href="http://wolfgang-schuetzelhofer.github.io/jcypher/toc.html">Table of Contents</a></td>
 </tr>
</table>