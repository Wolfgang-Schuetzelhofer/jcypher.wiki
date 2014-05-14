# Package Structure
This section describes the Java package and code structure of JCypher.
The JCypher root package is `iot.jcypher`.
<br/>There is a sub package `iot.jcypher.values` containing code which handles values and value expressions (layer 0 expressions). Primitive values are implemented by classes `JcString`, `JcNumber`, ... and complex values are implemented by classes `JcNode`, `JcRelation`, `JcPath`.
<br/>A value expression 