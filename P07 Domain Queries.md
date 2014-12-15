<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P06 Domain Mapping">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P08 Reduce Dependencies">Next</a></td>
 </tr>
</table>
***
## Domain Queries
Domain Queries provide the power and expressiveness of queries on a graph database, while being formulated on domain objects (graphs of pojos - plain old java objects) or on types of domain objects respectively.
[Domain Mapping](https://github.com/Wolfgang-Schuetzelhofer/jcypher/wiki/P06-Domain-Mapping) builds the basis, allowing to map complex business domains (in form of java object graphs) to graph databases. The fact, that the graph of domain objects is backed by a graph database, is key to domain queries. It allows to execute powerful and expressive queries, which perform complex navigations of the object graph,
because the queries are actually performed against the graph database.

You start creating a query for a certain domain by creating a DomainQuery object:
```Java
IDomainAccess da = // create an IDomainAccess
DomainQuery q = da.createQuery();
```
When you formulate a domain query, the goal is to retrieve one or more set(s) of domain objects which match certain criteria. For every such set you create a DomainObjectMatch.
```Java
DomainObjectMatch<Person> persons = q.createMatch(Person.class);
```
A DomainObjectMatch specifies a type. The resulting set will contain domain objects of that type or of its subtypes respectively.
DomainObjectMatch(es) can be created in multiple ways. The one shown above is the most basic one.
If you don't specify anything else, the DomainObjectMatch will result in a set containing all domain objects of the appropriate type(s) found in the domain graph.
Usually you will want to specify a couple of criteria in form of expressions, in order to select matching domain objects.
You can formulate different types of expressions.

### Predicate Expressions
They mostly express constraints on attributes of domain objects. Predicate expressions appear in form of WHERE clauses.
***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P06 Domain Mapping">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P08 Reduce Dependencies">Next</a></td>
 </tr>
</table>

