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
<br/>When accessing a domain you work against a slim interface: `IDomainAccess`. Most importantly `IDomainAccess` provides methods to store and to retrieve domain objects or graphs of domain objects respectively. You create instances of `IDomainAccess` by means of the factory class `DomainAccessFactory`. The root package for domain access related classes is `iot.jcypher.domain`.
```Java
IDBAccess dbAccess = // create an IDBAccess

// a domain name is required and must be unique within a database
String domainName = "PEOPLE-DOMAIN";

// create an IDomainAccess
IDomainAccess domainAccess =
   DomainAccessFactory.createDomainAccess(dbAccess, domainName);
```
### Storing Domain Objects
When you store a domain object in a graph database it is mapped as follows:
* The domain object is mapped to a node of the graph (call this node n_0).
* The node-label is derived from the domain object's type.
* Every attribute of the domain object which is of simple type (String, Number, Boolean, Date) is mapped to a property of the node.
* Every Attribute of the domain object which is of complex type is considered a domain object in turn and is appropriately mapped to a node (call this node n_1).
* Node n_0 is then connected to node n_1 via a relation.

In that way, starting with the first domain object, the entire object graph is navigated and appropriately stored to the graph database.
Navigation stops at leafs (i.e. objects which have at most attributes of simple type) or when a loop (cycle) in the object graph is detected.
```Java
Person person = // create a domain object
// Imagine the person has addresses, friends, parents,
// is related to a company...
// Starting with person you have an entire object graph

IDomainAccess domainAccess = // create an IDomainAccess

// Store the domain object,
// the entire object graph is mapped to the graph database.
List<JcError> errors = domainAccess.store(person);
if (errors.size() > 0)
	// handle errors
```
You can also store lists of domain objects.
```Java
List<Person> persons = // create a list of domain objects.

// Store the list of domain object,
List<JcError> errors = domainAccess.store(persons);
if (errors.size() > 0)
	// handle errors
```
For every domain object stored in the graph database you can retrieve a `SyncInfo` object, which you can ask for the object's id (i.e. the id of the node in the graph to which the object was mapped). Again you can retrieve the SyncInfo for a single domain object or for a list of domain objects.
```Java
// for a single domain object
SyncInfo syncInfo = domainAccess.getSyncInfo(person);
long personId = syncInfo.getId();

// for a list of domain objects
List<SyncInfo> syncInfos = domainAccess.getSyncInfos(persons);
```
***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P2 Query DSL Expressions">Next</a></td>
 </tr>
</table>