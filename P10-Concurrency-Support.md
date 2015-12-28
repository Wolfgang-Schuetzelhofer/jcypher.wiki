<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P09 Transactions">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P11 Reduce Dependencies">Next</a></td>
  <td></td>
  <td><a href="http://wolfgang-schuetzelhofer.github.io/jcypher/toc.html">Table of Contents</a></td>
 </tr>
</table>
***
## Concurrency Support
## (under development, will be released with JCypher 3.1.0)
When multiple clients access a database concurrently, you need mechanisms to ensure data consistency.
When multiple clients try to concurrently write data to the database, you have to avoid that inconsistent data are being stored in the database.
<br/>In order to ascertain consistent data in the graph database, JCypher provides a mechanism called **optimistic locking**.
<br/>How does it work?
Imagine you have two database clients.
Client 1 reads data from the db, client 2 reads data from the db.
Next client 1 modifies data in the db and after that client 2 tries to modify the same data.
JCypher, by means of optimistic locking, will detect the conflict and will avoid that client 2 stores the data and possibly leave inconsistent data in the database.
Instead client two will return an error (an optimistic locking error).
Internally JCypher uses version information on every node and relation to provide optimistic locking.
***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P09 Transactions">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P11 Reduce Dependencies">Next</a></td>
  <td></td>
  <td><a href="http://wolfgang-schuetzelhofer.github.io/jcypher/toc.html">Table of Contents</a></td>
 </tr>
</table>