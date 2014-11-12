# Welcome to the JCypher wiki
<table style="width: 100%">
 <tr>
  <td>Current Release</td>
  <td>1.0.0</td>
  <td><a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/releases">download<br/>release</a></td>
  <td><a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher/tree/1.0.0">repository<br/>release tag</a></td>
  <td><a href="https://github.com/Wolfgang-Schuetzelhofer/jcypher">master<br/>(trunk)</a></td>
 </tr>
 <tr>
  <td>Upcoming Release, planned:<br/><b><u>17.11.2014</u></b></td>
  <td>2.0.0</td>
  <td colspan="3">please see also: <a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P7 Outlook (Roadmap)">Outlook (Roadmap)</a></td>
 </tr>
</table>
**JCypher** aims to provide seamlessly integrated Java access to graph databases (Neo4J) at different levels of abstraction.
* At the bottom level a 'Native Java DSL' called **JCypher-Query-DSL** allows to intuitively and comfortably formulate queries against graph databases. The DSL (Domain Specific Language) is implemented in form of a fluent Java API. The DSL is based on the Cypher language. Hence the name **JCypher**.  (The Cypher Language is developed as part of the Neo4J Graph Database by 'Neo Technology'). The DSL provides all the power and expressiveness of the Cypher language.

* At the next level of abstraction, access to graph databases is provided based on a generic graph model. The model consists of nodes, relations, and paths, together with properties, labels, and types. While simple, the model allows to easily navigate and manipulate graphs.

* At the top level, arbitrarily complex business domains can be mapped to graph databases in a completely non-invasive way (not even annotations invading the business model).

* At this level **'Domain Queries'** provide the power and expressiveness of queries on a graph database, while being formulated on domain objects or on types of domain objects respectively.

* Additionally, JCypher provides database access in a uniform way to remote as well as to embedded databases (including in-memory databases).

**Note:** JCypher binaries and sources are now available on **maven central** (http://search.maven.org/, search for '**jcypher**'). You can simply add the dependencies to JCypher to your project's **pom.xml** (in case you build your project with maven).

**Note:** The bottom level of abstraction (JCypher-Query-DSL) and the next level (generic graph model) as well as the uniform way to access Neo4J graph databases are included in **Release 1.0.0** of JCypher. The top level of abstraction for graph database access as well as 'Domain Queries' are currently under development and are subject to later releases of **JCypher**.
<br/>Please have a look at [Outlook (Roadmap)](https://github.com/Wolfgang-Schuetzelhofer/jcypher/wiki/P7-Outlook-(Roadmap)).


Please have also a look at: https://github.com/Wolfgang-Schuetzelhofer/jcypher_eclipse/wiki.
<br/>Here you find  a plugin for the Eclipse IDE, which provides support for creating and editing JCypher-Query-DSL expressions.


**Content**
* [Accessing Graph Databases](/Wolfgang-Schuetzelhofer/jcypher/wiki/P1 Accessing Graph Databases)
* [Query DSL Expressions](/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Query DSL Expressions)
* [Package Structure](/Wolfgang-Schuetzelhofer/jcypher/wiki/P3 Package Structure)
* [Code Snippets](/Wolfgang-Schuetzelhofer/jcypher/wiki/P4 Code Snippets)
* [Getting Started](/Wolfgang-Schuetzelhofer/jcypher/wiki/P5 Getting Started)
* [Dependencies](/Wolfgang-Schuetzelhofer/jcypher/wiki/P6 Dependencies)
* [Outlook (Roadmap)](/Wolfgang-Schuetzelhofer/jcypher/wiki/P7 Outlook (Roadmap))
* [Future Zone](/Wolfgang-Schuetzelhofer/jcypher/wiki/P8 Future-Zone)
* [Future Zone Continued](/Wolfgang-Schuetzelhofer/jcypher/wiki/P9 Future Zone Continued)

**Release Naming Strategy**
<br/>Format: n1.n2.n3
With n1, n2, n3 integer values such that: n1 ... major release number, n2 ... minor release number, n3 ... fix release number.
<br/>n1 changes when new major features are added.
<br/>n2 changes when existing features are enhanced or minor features are added.
<br/>n3 changes when problem- or bug fixes are added.
***

<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P1 Accessing Graph Databases">Next</a></td>
 </tr>
</table>