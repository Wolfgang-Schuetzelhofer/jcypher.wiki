### Expressions
Expressions of the JCypher language are logically organized in 4 layers.
<br/>We will examine the 4 layers bottom up, explaining their role in the context of the JCypher language, underpinned with short examples.
<div/>**Layer 0 - Value Expressions**
<br/>Values are elements of the 'Property Graph'.
<br/>There are primitive values like e.g. 'strings' or 'numbers' (they are mostly found as values of properties in nodes and relations).
<br/>And there are complex values, which are 'Nodes', 'Relations' (aka 'Relationships' in Cypher), and 'Paths'.
<br/>Operations and Functions performed on these values, thereby yielding other values, are called 'Value Expressions'.
* Examples:
<br/>Nodes are represented be class `JcNode`. If we have a node: `JcNode n = new JcNode("n");` ("n" is the node's identifier). Then we can formulate:
<br/>`n.stringProperty("name").length();` --- which accesses the node's property "name" as a string and calculates its length.
<br/>`a.stringProperty("name").concat("<->").concat(b.stringProperty("name"));` --- concatenates the "name" properties of two nodes (a, b) with a string constant. (This maps to the Cypher expression: `a.name + '<->' + b.name`).
<br/>`a.numberProperty("amount").plus(b.numberProperty("amount"));` --- calculates the sum of the "amount" properties of two nodes (a, b).
<br/>Given that 'r' is a 'Relation', represented by class `JcRelation`. `JcRelation r = new JcRelation("r");`
<br/>`r.startNode();` --- answers the start node of the relation.

**Layer 1 - Graph Expressions**
<br/>Graph Expressions use values and value expressions as arguments in order to formulate higher order expressions. That means, these expressions target greater portions of the graph, sometimes even the entire graph, rather than distinct values. There are several types of graph expressions used to query or update different aspects of the graph.
* **Pattern Expressions**
<br/>Are used to formulate Patterns (of nodes, relations, or paths) to be matched against or created within the graph.
<br/>* Example:
<br/>`...node(director).property("name").value("Oliver Stone").relation().node(movie);` --- can be used to match or create portions of a graph.
* **Predicate Expressions**
<br/>Serve to express and evaluate predicates (evaluating a predicate results in a boolean value).
<br/>* Example:
<br/>`...valueOf(n.property("firstName")).EQUALS("charlie").AND()...`
* **Collection Expressions**
<br/>Return collections of elements and allow to 'filter', 'extract', or otherwise manipulate the results.
<br/>* Example:
<br/>`EXTRACT().valueOf(n.property("age")).fromAll(n).IN(p.nodes())` --- returns a collection containing the "age" properties of all nodes of path 'p'
* **Result Expressions**
<br/>Are the means to specify what (in terms of evaluation results of expressions) should be returned from the query or should be used in subsequent query parts respectively. The specified evaluation results can furthermore be assigned to distinct identifiers. Additionally, some expressions are provided which serve to filter and order the result in case it is a collection.
<br/>* Examples:
<br/>`...value(n.property("name")).AS(personName)` --- evaluates the "name" property of node 'n' and assigns it to 'personName' (a `JcString`).
<br/>`...value(p.nodes()).AS(allPersons).ORDER_BY("age")` --- returns all nodes of path 'p', orders the result by property "age" (ascending) and assigns it to 'allPersons' (a `JcCollection`).
* **Index Expressions**
<br/>Serve to create or drop indexes on node labels and to give hints on using indexes when querying a graph.
<br/>* Examples:
<br/>`CREATE_INDEX.onLabel("Person").forProperty("name");`
<br/>`USING.INDEX("Person").on(n.property("name"));`