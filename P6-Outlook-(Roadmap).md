<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P5 Getting Started">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P7 Future-Zone">Next</a></td>
 </tr>
</table>
***
## Outlook (Roadmap)
Note: The comments on future releases only contain the added features with respect to the previous release (not a complete description of the release contents).
<table style="width: 100%">
 <tr>
  <td width="150px"><i><u>PRESENT</u></i></td>
  <td width="100px">Milestone<br/>Release 1.0.0</td>
  <td>Features:
<br/>- <b>Fluent API to formulate JCypher expressions in order to query a Neo4J database.</b>
<br/>- <b>Mapper from JCypher to Cypher.</b>
<br/>- <b>Mapper to JSON.</b>
<br/>Includes automatic extraction of parameters (literals are automatically detected and wherever possible replaced with parameters in order to speed up queries in repeated scenarios)
<br/>- <b>Access to Neo4j databases.</b> 
<br/>You can access Neo4j databases in a uniform way, no matter if you access a remote database, an embedded database, or an in-memory database.
<br/>- <b>A Graph Model as Query Result Model</b>
<br/>Queries against the database result in an easily navigable and modifyable graph model.
</td>
 </tr>
</table>
<table style="width: 100%">
 <tr>
  <td><a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/releases">download release</a></td>
  <td><a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/tree/0.4.0">repository release tag</a>    </td>
  <td><a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher">master (trunk)</a></td>
 </tr>
</table>
***
<table style="width: 100%">
 <tr>
  <td width="150px"><i>FUTURE</i></td>
  <td width="100px">Release 1.1.0</td>
  <td>- Some enhancements of the graph model will be added.
<br/>- JCypher will be partitioned into three projects. A JCypher main project and two sub-projects. The two sub-projects will contain classes and dependencies for accessing remote databases on the one hand and for accessing embedded and in-memory databases on the other hand. This will enable to import only those classes and dependencies which are needed for a specific type of database access.
<br/>- JCypher will be provided in a central maven repository, so you can simply add the dependencies in your project's pom.xml.
</td>
 </tr>
</table>
***
<table style="width: 100%">
<tr>
  <td width="150px"><i>PAST</i></td>
  <td width="100px">Release 0.4.0</td>
  <td>Features:
<br/>- <b>Fluent API to formulate JCypher expressions.</b>
<br/>- <b>Mapper from JCypher to Cypher.</b>
<br/>- <b>Mapper to JSON.</b>
<br/>Includes automatic extraction of parameters (literals are automatically detected and wherever possible replaced with parameters in order to speed up queries in repeated scenarios)
<br/>- <b>Access to Neo4j databases.</b> 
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
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P5 Getting Started">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P7 Future-Zone">Next</a></td>
 </tr>
</table>