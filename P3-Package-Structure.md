<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Expressions">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P4 Getting Started">Next</a></td>
 </tr>
</table>
***
## Package Structure
**Note:** in the current master (trunk) I have done some repackaging after release 0.3.0.
<br/>This section (Package Structure) will be updated with the upcoming release 0.4.0, currently it describes the structure according to release 0.3.0.

This section briefly describes the Java package and code structure of JCypher.
<br/>The JCypher root package is `iot.jcypher`.
There is a sub package `iot.jcypher.values` containing code which handles values and value expressions (layer 0 expressions). Primitive values are implemented by classes `JcString`, `JcNumber`, ... and complex values are implemented by classes `JcNode`, `JcRelation`, `JcPath`.
<br/>A value expression is constructed starting with an instance of a value class. Value classes implement methods which can be concatenated in order to formulate value expressions.
<br/>* Example:
<br/>Note: Constructors of value classes take a string argument which represents an identifier.
<br/>`JcNode a = new JcNode("a");`
<br/>`JcNode b = new JcNode("b");` then
<br/>`a.stringProperty("name").concat("<->").concat(b.stringProperty("name"));` --- is a value expression which concatenates the "name" properties of two nodes with a string constant. (This maps to the Cypher expression: `a.name + '<->' + b.name`).

As sub packages of the root you find `iot.jcypher.api` and `iot.jcypher.ast`. The first one handles the API aspect of graph expressions (layer 1 expressions). It contains classes which implement the fluent API used to create graph expressions.
<br/>The second one contains code that is used in the background to construct the AST (Abstract Syntax Tree), which is the actual model of the expressions. Code that processes JCypher expressions, such as the mapper to Cypher, works upon this model.
<br/>You start formulating graph expressions in one of two possible ways:
<br/>Either you start with a clause factory class:
<br/>* Example:
<br>`MATCH.node(director).property("name").value("Oliver Stone").relation().node(movie)`
<br/>Or you start with an expression factory class:
<br/>* Example:
<br>`WHERE.valueOf(persons.property("name")).IN(`<b>C.</b>`COLLECT().property("name").from(friends))`
<br/>That's the case when graph expressions are combined (one graph expression contains another graph expression of different type). In the example above a predicate expression contains a collection expression. The factory class for collection expression is **C**.

This leads us to two more packages which can be found as sub packages of `iot.jcypher.factories`. Package `iot.jcypher.factories.clause` contains the clause factory classes (`MATCH`, `WHERE`, `RETURN`, `WITH`, ...). Package `iot.jcypher.factories.xpression` contains the expression factory classes (`C` .. for collections, `P` .. for predicates, ...).

In the root package `iot.jcypher` you find class `JcQuery`. A JCypher query which serves as a container for clauses and which represents a JCypher expression at the topmost expression layer (layer 3), is constructed as an instance of `JcQuery`.
<br/>* Example:
<br/>`JcQuery query = new JcQuery();`
<br/>`query.setClauses(new IClause[] {`
<br/>&nbsp;&nbsp;&nbsp;`CREATE.node(shakespeare).property("lastname").value("Shakespeare"),`
<br/>&nbsp;&nbsp;&nbsp;`CREATE.node(playCaesar).property("title").value("Julius Caesar")`
<br/>});

Another important class you find in the root package is `CypherWriter`. That class together with its inner classes performs the mapping of JCypher to Cypher expressions.

Also in the root package you find class `JSONWriter`, which performs the mapping of JCypher Queries to JSON.

Class `JC` in the root package serves as factory class for expressions that have not (yet) found a more suitable factory. E.g. `JC.timeStamp()`.

In the package `iot.jcypher.samples` you currently find two classes:
<br/>-`ShakespeareGraph`. It contains JCypher expressions for constructing and querying the 'Shakespeare Graph'. It is based on the 'Shakespeare Graph' which is a sample provided in the book 'Graph Databases' by Ian Robinson, Jim Webber, and Emil Eifrem.
<br/>-`MovieDatabase`. A sample constructing and querying the 'Movie Database'. It is based on the 'Movie Database' sample, provided in the Neo4j Manual in the Tutorials section. More samples will follow in the future.

***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Expressions">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P4 Getting Started">Next</a></td>
 </tr>
</table>