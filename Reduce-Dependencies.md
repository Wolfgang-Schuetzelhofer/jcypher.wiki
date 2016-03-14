<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P10 Concurrency Support">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P12 Outlook (Roadmap)">Next</a></td>
  <td></td>
  <td><a href="http://wolfgang-schuetzelhofer.github.io/jcypher/toc.html">Table of Contents</a></td>
 </tr>
</table>
***
## Reduce Dependencies

If you add a JCypher dependency to your project's pom.xml, you implicitly also add dependencies to a couple of other components.
JCypher provides database access in a uniform way to remote as well as to embedded databases (including in-memory databases). It needs different libraries for remote database access compared to embedded or in-memory database access.

Have a look at an [excerpt of JCypher's pom.xml](https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/src/test/resources/pom_snippets/pom_jcypher.xml) covering the dependencies to libraries needed for the different types of database access.

In many cases you will not use all three kinds of database access in your project, and you may want to get rid of the extra dependencies you don't need (this will reduce the footprint of your application). You can do so by defining **exclusions** in your project's **pom.xml**.
<br/>Following you find three excerpts from pom.xml files showing configurations for different kinds of database access. Of course you can also use combinations of these. If you don't define any of these exclusions, you are able to use all three kinds of database access (remote, embedded, in-memory) at the same time.

[Remote database access](https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/src/test/resources/pom_snippets/pom_remote.xml)
<br/>[Embedded database access](https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/src/test/resources/pom_snippets/pom_embedded.xml)
<br/>[In-memory database access](https://github.com/Wolfgang-Schuetzelhofer/jcypher/blob/master/src/test/resources/pom_snippets/pom_in_memory.xml)

***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P10 Concurrency Support">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P12 Outlook (Roadmap)">Next</a></td>
  <td></td>
  <td><a href="http://wolfgang-schuetzelhofer.github.io/jcypher/toc.html">Table of Contents</a></td>
 </tr>
</table>
