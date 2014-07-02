<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Query DSL Expressions">Next</a></td>
 </tr>
</table>

***

## JCypher-Query-DSL
builds the bottom level of abstraction provided by **JCypher** in order to access graph databases.
<br/>**JCypher-Query-DSL** is a  'Native Java DSL (Domain Specific Language)' for the **Cypher Language**.(The Cypher Language is developed as part of the Neo4J Graph Database by 'Neo Technology').
<br/>**JCypher-Query-DSL** provides a seamlessly integrated Graph-Query-Language for Java, which allows to fluently create, read, and edit expressions of the language.
* "The Cypher Language is a declarative graph query language that allows for expressive and efficient querying and updating of the graph store." -> an excerpt from the Neo4J Manual on the Cypher Language. The graph store holds a 'Property Graph' upon which Cypher Expressions are designed. (For more information on the Cypher Language please have a look at the Neo4J Manual).
* A 'Native Java DSL' basically is a fluent Java API, which allows to concatenate method calls in order to build complex language expressions. An example:
<br/>`MATCH.node(director).property("name").value("Oliver Stone").relation().node(movie);` is a JCypher Expression which maps to the Cypher Expression:
<br/>`MATCH (director{name:'Oliver Stone'})--(movie)`.
<br/>Such a 'Native Java DSL' has a couple of advantages:
 * It seamlessly integrates with Java.
 * You don't need a special parser for the DSL.
 * You don't need a special language editor.
 * You can create an AST (Abstract Syntax Tree) on the fly.
 * Any Java IDE supports formulating the expressions by e.g. providing completion proposals out of the box.

***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Query DSL Expressions">Next</a></td>
 </tr>
</table>
