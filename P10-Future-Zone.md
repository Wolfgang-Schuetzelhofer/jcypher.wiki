<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P09 Outlook (Roadmap)">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P11 Future Zone Continued">Next</a></td>
 </tr>
</table>
***
##Future Zone
This section aims to serve as an incubator for new ideas as they evolve over time.
<br/>On the one hand new ideas about future development directions of JCypher.
On the other hand general ideas about graph databases and how they might influence the way we architect, design, and implement our applications in the future.
<br/>**Note:** This section will be edited regularly, the outlined ideas being elaborated in more detail.
<table border="2px">
 <tr>
  <td>Content of this section will not be removed in the future, even if ideas have already been implemented in JCypher, or have been discarded. This will allow to trace ideas and how they evolve (have evolved) over time.</td>
 </tr>
</table>

**Some general ideas concerning graph databases:**
<br/>After some time working with Neo4j, I am convinced that graph databases are not only the best solution for storing and of course for retrieving
highly connected data, but also for storing and querying many of today's application's data. I would even add a plus for the schema free approach.
Usually, in solutions with relational databases as backend, constraints and business rules are split between schema definitions on the database and constraints
implemented in the application code. I would prefer having all those constraints and rules in a single place.

My feeling is that graph databases have the potential to substantially change the way how we architect, design, and implement our applications in the future (maybe also how we model them).
<br/>I think e.g. about relations or relationships as first class citizens in our design of application models.

Let's construct a simple example about `Person(s)` and `Address(es)`:
<br/>In one application domain we could be interested in relationships between `Person(s)` and `Address(es)` (e.g. a sales application (relationship: shipTo)).
<br/>In another application domain we could be interested in relationships between different `Persons` (e.g. a social media application (relationship: friends)).
<br/>In common approaches that we apply today, reusing Person across different domains would be very difficult (if not impossible).
<br/><u>Why?:</u>
<br/>For domain 1 (sales application) we would design a method `getShippingAddress()` in class Person, whereas for domain 2 (social media application) we would design a method `getFriends()` in class Person.
<br/>In that way we end up 'enriching' class `Person` with a lot of navigation methods, of which we are only interested in a small number in the context of a single domain.
<br/>Alternatively, viewing relationships as first class citizens of a domain (relationships actually structure a domain), we could end up with domain specific relationship classes such as `SalesApp` and `SocialApp`.
These classes then would implement domain specific navigation methods: e.g. `SalesApp.getShippingAddress(Person aPerson)`; `SocialApp.getFriends(Person aPerson)`,
thus allowing us to easily reuse class (or entity) `Person` across different domains (without polluting it with navigation methods of many different domains).
<br/>This idea is strongly impacted by chapter 'Cross-Domain Models' of the book 'Graph Databases'.
<br/>This shall be seen as just one example of how graph databases might influence (change) the way we design our applications.

**Future development directions for JCypher:**
* Provide access to graph databases at a 'higher level of abstraction'.
<br/>The idea is to map complex business domains in form of Java object graphs to  graph databases.
<br/>*** Firstly by providing a default generic mapping, which allows to store and retrieve object graphs without the need of any additional configuration.
<br/>*** Secondly by providing a means to configure how to map a Java object graph to nodes and relations of a property graph by means of a fluent Java API (i.e. an additional 'Native Java DSL' actually).
<br/>What is the advantage of the secondly mentioned approach?
<br/>While common mapping mechanisms (e.g. Spring Data Neo4J) utilize annotations to define the mapping of objects, attributes, and relationships, the targeted approach uses a 'Native Java DSL' to specify the mapping. On the one hand this allows for specifying the mapping in an intuitive and IDE-tool supported way (just like the JCypher-Query-DSL). On the other hand it is completely non-invasive for the domain objects (not even annotations invading the domain objects).
The plan is to develop a specific 'Native Java DSL' which utilizes the 'JCypher-Query-DSL' in order to define the mapping(s) in form of 'mapping expressions'. These 'mapping expressions' will be contained in 'configuration classes' which are separate from the business model classes. This allows to map the same graph to different models as well as to map the same model to different graphs (all done completely non-invasive for the model classes).

* Encapsulate complex graph algorithms.
<br/>The idea is to provide simple interfaces to hide the complexity of advanced graph algorithms.

* Multi-Domain-Approach.
<br/>The idea is to reuse 'Entities' across multiple business domains. This requires new design approaches, as well as concepts about how JCypher could support it.

* Using graphs to express constraints on other graphs.
<br/>The idea is to design a 'meta model' which itself is stored as a property graph, and which expresses constraints (business rules) on other graphs.
***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P09 Outlook (Roadmap)">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/P11 Future Zone Continued">Next</a></td>
 </tr>
</table>