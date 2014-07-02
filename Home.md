# Welcome to the JCypher wiki
<table style="width: 100%">
 <tr>
  <td>Current Release</td>
  <td>0.4.0</td>
  <td><a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/releases">download<br/>release</a></td>
  <td><a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/tree/0.4.0">repository<br/>release tag</a></td>
  <td><a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher">master<br/>(trunk)</a></td>
 </tr>
 <tr>
  <td>Upcoming Release, planned:<br/><b><u>28.07.2014</u></b></td>
  <td>1.0.0</td>
  <td colspan="3">please see also: <a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P6 Outlook (Roadmap)">Outlook (Roadmap)</a></td>
 </tr>
</table>
### Please note: This documentation as well as the code in the repository are in an early development (incubation) state!
**JCypher** aims to provide seamlessly integrated Java access to graph databases (Neo4J) at different levels of abstraction.
* At the bottom level a 'Native Java DSL' in form of a fluent Java API allows to intuitively and comfortably formulate queries against graph databases. The DSL (Domain Specific Language) is based on the Cypher language. Hence the name **JCypher**.  (The Cypher Language is developed as part of the Neo4J Graph Database by 'Neo Technology'). The DSL provides all the power and expressiveness of the Cypher language.
* At the next level of abstraction, access to graph databases is provided based on a generic graph model. The model consists of nodes, relations, and paths, together with properties, labels, and types. While simple, the model allows to easily manipulate graphs.
* At the top level, arbitrarily complex business domains can be mapped to graph databases in a completely non-invasive way (not even annotations invading the business model).
* Additionally, JCypher provides database access in a uniform way to remote as well as to embedded databases (including in-memory databases).

Note: The bottom level of abstraction (JCypher-Query-DSL) and the next level (generic graph model) will be delivered with the upcoming **Release 1.0.0** of JCypher. The top level of abstraction for graph database access is subject to **Release 2.0.0** of **JCypher**.


Please have also a look at: https://github.com/Wolfgang-Schuetzelhofer/jcypher_eclipse/wiki.
<br/>Here you find  a plugin for the Eclipse IDE, which provides support for creating and editing JCypher-Query-DSL expressions.


**Content**
* [Query DSL Intro](/Wolfgang-Schuetzelhofer/jcypher/wiki/P1 Query DSL Intro)
* [Query DSL Expressions](/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Query DSL Expressions)
* [Package Structure](/Wolfgang-Schuetzelhofer/jcypher/wiki/P3 Package Structure)
* [Code Snippets](/Wolfgang-Schuetzelhofer/jcypher/wiki/P4 Code Snippets)
* [Getting Started](/Wolfgang-Schuetzelhofer/jcypher/wiki/P5 Getting Started)
* [Outlook (Roadmap)](/Wolfgang-Schuetzelhofer/jcypher/wiki/P6 Outlook (Roadmap))
* [Future Zone](/Wolfgang-Schuetzelhofer/jcypher/wiki/P7 Future-Zone)

***

<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P1 Query DSL Intro">Next</a></td>
 </tr>
</table>