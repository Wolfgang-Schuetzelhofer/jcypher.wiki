<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Query DSL Expressions">Next</a></td>
 </tr>
</table>
***
## Domain Mapping
**JCypher** allows to map complex business domains to graph databases. You can take an arbitrarily complex graph of domain objects (pojos (plain old java objects)) and store it in a straight forward way into a graph database for later retrieval. You do not need to modify your domain object classes in any way. You even do not add annotations.
Moreover JCypher provides a default mapping so you don't write a single line of mapping code or of mapping configuration.
<br/>When accessing a domain you work against a slim interface: `IDomainAccess`. Most importantly `IDomainAccess` provides methods to store and to retrieve domain objects or graphs of domain objects respectively. The root package for domain access related classes is `iot.jcypher.domain`.
***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Query DSL Expressions">Next</a></td>
 </tr>
</table>
