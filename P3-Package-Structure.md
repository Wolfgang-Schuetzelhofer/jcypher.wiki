# Package Structure
This section briefly describes the Java package and code structure of JCypher.
<br/>The JCypher root package is `iot.jcypher`.
There is a sub package `iot.jcypher.values` containing code which handles values and value expressions (layer 0 expressions). Primitive values are implemented by classes `JcString`, `JcNumber`, ... and complex values are implemented by classes `JcNode`, `JcRelation`, `JcPath`.
<br/>A value expression is constructed starting with an instance of a value class. Value classes implement methods which can be concatenated in order to formulate value expressions.
<br/>* Example:
<br/>Note: Constructors of value classes take a string argument which represents an identifier.
<br/>`JcNode a = new JcNode("a");`
<br/>`JcNode b = new JcNode("b");` then
<br/>`a.stringProperty("name").concat("<->").concat(b.stringProperty("name"));` --- is a value expression which concatenates the "name" properties of two nodes with a string constant. (This maps to the Cypher expression: `a.name + '<->' + b.name`).

Under the root package you also find the packages `iot.jcypher.api` and `iot.jcypher.ast`. The first one handles the API aspect of graph expressions (layer 1 expressions). It contains classes which implement the fluent API used to create graph expressions.
<br/>The second one contains code that is used in the background to construct the AST (Abstract Syntax Tree), which is the actual model of the expressions. Code that processes JCypher expressions, such as the mapper to Cypher, works upon this model.
<br/>You start formulating graph expressions in one of two possible ways:
<br/>Either you start with a clause factory class:
<br/>* Example:
<br>