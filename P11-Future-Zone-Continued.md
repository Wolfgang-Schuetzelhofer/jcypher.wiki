<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P10 Future Zone">Previous</a></td>
 </tr>
</table>
***
## Future Zone Continued
This section continues the **Future Zone**.
<table border="2px">
 <tr>
  <td>Content of this section will not be removed in the future, even if ideas have already been implemented in JCypher, or have been discarded. This will allow to trace ideas and how they evolve (have evolved) over time.</td>
 </tr>
</table>
Starting with release 2.1.0 and stepwise extended with subsequent releases, JCypher provides:
<br/>**Domain Queries** - A powerful approach to analyse and query business domains.

At a higher level of abstraction, JCypher provides mapping of arbitrarily complex business domains to property graphs (Neo4J).
Firstly, a default (generic) mapping is provided, which allows domain objects ('graphs' of pojos (plain old java objects)) to be stored to a graph database in a straight forward way.
No additional configuration except for database access is needed. Simply construct your domain objects, instantiate a `DomainAccess` and call `store(domainObjects)` --> `domainObjects` is a list containing the objects you want to persist. The 'graph' of domain objects is mapped to and stored in the graph database.

Additionally, configuration of how to map domain objects to elements (nodes, relations) of a graph database, by means of a 'Native Java DSL', is (will be) provided. That is especially useful, if you want to map a graph to a domain which did not originally create the graph.

While a major advantage of the previously mentioned approach is the ability to easily persist and retrieve domain objects without the need to design and configure complex database schemas (as e.g. with relational databases),
<br/>**the true power** comes from the fact that the 'graph' of domain objects is backed by a graph database (Neo4J).
It allows to execute **powerful queries on your business domain** performing complex navigations of the object graph, because the queries are actually performed against the graph database.

As a simple example think of an instance of a class `Person` which contains a list `addresses`, holding objects of type `Address`. To query a person for its addresses is straight forward and performant.
<br/>But given you have an `Address` and you want to know all `Persons` who live at this `Address`, a traditional approach is of high complexity and mostly of poor performance.

You would have to iterate over all `Persons` and test each one if it is related to the specific `Address` in order to collect those Persons.

Now when your business domain is backed by a graph database, the link between `Person` and `Address` is explicitly stored as a relationship and can easily be traversed in both directions.
<br/>No need for joins (which often bear performance problems) as with relational databases.
The more traversals you want to do in your query, the more advantage you gain when having your domain backed by a graph database.

JCypher provides (will provide) a powerful **'Domain Query Language'**, which strongly inherits from the graph query language 'CYPHER' or JCypher's 'Query-DSL' respectivley.
<br/>But in contrast it allows to formulate queries on the domain objects or their types respectively (instead of formulating queries on nodes and relations of a graph).

***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P10 Future Zone">Previous</a></td>
 </tr>
</table>