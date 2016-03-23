<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/Generic Domain Model">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/Transactions">Next</a></td>
  <td></td>
  <td><a href="http://wolfgang-schuetzelhofer.github.io/jcypher/toc.html">Table of Contents</a></td>
 </tr>
</table>
***
## Domain Access using JSON
To open JCypher's **Domain Mapping** and **Domain Query** features for access from other, possibly remote, systems, [**JSON**](http://www.json.org/) Facades are provided.  
This for example allows to implement a server running JCypher in a way, that the server provides [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) services which accept and / or return JSON encoded data. The server code itself communicates with JCypher using the upper mentioned JSON Facades.  
A project [**JCypher-Server**](https://github.com/Wolfgang-Schuetzelhofer/jcypher-server), which utilizes this approach is currently under development.  

**Note:** JSON Facades will provide access to all of JCypher's features concerning **Domain Mapping** and **Domain Query**. However that's not the case right now. JSON Facades will grow in functionality over the next couple of releases. In fact, requirements for JSON Facades are currently driven by the previously mentioned project JCypher-Server.
### JSONDBFacade
(iot.jcypher.facade.JSONDBFacade)
```Java
// create a database access
IDBAccess dbAccess = ...

// instantiate a JSONDBFacade
// Note: setPrettyFormat(..) is optional
JSONDBFacade dbFacade = new JSONDBFacade(dbAccess)
   .setPrettyFormat(Format.PRETTY_1);

// query the domains available in the database
String domains = dbFacade.getDomains();
```
This will return a JSON array containig a list of domain names.  
For example:
```json
["PEOPLE-DOMAIN", "SALES-DOMAIN"]
```
### JSONDomainFacade
(iot.jcypher.facade.JSONDomainFacade) returns a JSON representation of a domain model.
```Java
// create a database access
IDBAccess dbAccess = ...

// create a domain access
// (must be a generic domain access)
IGenericDomainAccess gda = DomainAccessFactory
   .createGenericDomainAccess(dbAccess, "PEOPLE-DOMAIN");

// instantiate a JSONDomainFacade
// Note: setPrettyFormat(..) is optional
JSONDomainFacade domainFacade = new JSONDomainFacade(gda)
   .setPrettyFormat(Format.PRETTY_1);

// retrieve a JSON representation of the domain model
String model = domainFacade.getDomainModel();
```
This will return a JSON representation of a domain model.  
For example:
```json
{
    "domainName":"PEOPLE-DOMAIN",
    "types":[
        {
            "name":"iot.jcypher.samples.domain.people.model.Address",
            "kind":"CLASS",
            "extends":[
                "java.lang.Object"
            ],
            "implements":[
                "iot.jcypher.samples.domain.people.model.PointOfContact"
            ],
            "fields":[
                {
                    "name":"street",
                    "type":"java.lang.String",
                    "buildIn":true
                },
                {
                    "name":"number",
                    "type":"int",
                    "buildIn":true
                },
                {
                    "name":"area",
                    "type":"iot.jcypher.samples.domain.people.model.Area",
                    "buildIn":false
                }
            ]
        },
        {
            "name":"iot.jcypher.samples.domain.people.model.Area",
            "kind":"CLASS",
            "extends":[
                "java.lang.Object"
            ],
            "fields":[
                {
                    "name":"areaCode",
                    "type":"java.lang.String",
                    "buildIn":true
                },
                {
                    "name":"name",
                    "type":"java.lang.String",
                    "buildIn":true
                },
                {
                    "name":"areaType",
                    "type":"iot.jcypher.samples.domain.people.model.AreaType",
                    "buildIn":false
                },
                {
                    "name":"partOf",
                    "type":"iot.jcypher.samples.domain.people.model.Area",
                    "buildIn":false
                }
            ]
        },
        {
            "name":"iot.jcypher.samples.domain.people.model.AreaType",
            "kind":"ENUM",
            "extends":[
                "java.lang.Enum"
            ],
            "fields":[
                {
                    "name":"DISTRICT",
                    "type":"iot.jcypher.samples.domain.people.model.AreaType",
                    "buildIn":false
                },
                {
                    "name":"URBAN_DISTRICT",
                    "type":"iot.jcypher.samples.domain.people.model.AreaType",
                    "buildIn":false
                },
                {
                    "name":"CITY",
                    "type":"iot.jcypher.samples.domain.people.model.AreaType",
                    "buildIn":false
                },
                {
                    "name":"VILLAGE",
                    "type":"iot.jcypher.samples.domain.people.model.AreaType",
                    "buildIn":false
                },
                {
                    "name":"STATE",
                    "type":"iot.jcypher.samples.domain.people.model.AreaType",
                    "buildIn":false
                },
                {
                    "name":"COUNTRY",
                    "type":"iot.jcypher.samples.domain.people.model.AreaType",
                    "buildIn":false
                },
                {
                    "name":"CONTINENT",
                    "type":"iot.jcypher.samples.domain.people.model.AreaType",
                    "buildIn":false
                },
                {
                    "name":"PLANET",
                    "type":"iot.jcypher.samples.domain.people.model.AreaType",
                    "buildIn":false
                }
            ]
        },
        {
            "name":"iot.jcypher.samples.domain.people.model.Company",
            "kind":"CLASS",
            "extends":[
                "iot.jcypher.samples.domain.people.model.Subject"
            ],
            "fields":[
                {
                    "name":"name",
                    "type":"java.lang.String",
                    "buildIn":true
                }
            ]
        },
        {
            "name":"iot.jcypher.samples.domain.people.model.EContact",
            "kind":"CLASS",
            "extends":[
                "java.lang.Object"
            ],
            "implements":[
                "iot.jcypher.samples.domain.people.model.PointOfContact"
            ],
            "fields":[
                {
                    "name":"type",
                    "type":"iot.jcypher.samples.domain.people.model.EContact$EContactType",
                    "buildIn":false
                },
                {
                    "name":"eAddress",
                    "type":"java.lang.String",
                    "buildIn":true
                }
            ]
        },
        {
            "name":"iot.jcypher.samples.domain.people.model.EContact$EContactType",
            "kind":"ENUM",
            "extends":[
                "java.lang.Enum"
            ],
            "fields":[
                {
                    "name":"EMAIL",
                    "type":"iot.jcypher.samples.domain.people.model.EContact$EContactType",
                    "buildIn":false
                },
                {
                    "name":"TELEPHONE",
                    "type":"iot.jcypher.samples.domain.people.model.EContact$EContactType",
                    "buildIn":false
                }
            ]
        },
        {
            "name":"iot.jcypher.samples.domain.people.model.Gender",
            "kind":"ENUM",
            "extends":[
                "java.lang.Enum"
            ],
            "fields":[
                {
                    "name":"FEMALE",
                    "type":"iot.jcypher.samples.domain.people.model.Gender",
                    "buildIn":false
                },
                {
                    "name":"MALE",
                    "type":"iot.jcypher.samples.domain.people.model.Gender",
                    "buildIn":false
                }
            ]
        },
        {
            "name":"iot.jcypher.samples.domain.people.model.Person",
            "kind":"CLASS",
            "extends":[
                "iot.jcypher.samples.domain.people.model.Subject"
            ],
            "fields":[
                {
                    "name":"firstName",
                    "type":"java.lang.String",
                    "buildIn":true
                },
                {
                    "name":"lastName",
                    "type":"java.lang.String",
                    "buildIn":true
                },
                {
                    "name":"gender",
                    "type":"iot.jcypher.samples.domain.people.model.Gender",
                    "buildIn":false
                },
                {
                    "name":"eyeColor",
                    "type":"java.lang.String",
                    "buildIn":true
                },
                {
                    "name":"father",
                    "type":"iot.jcypher.samples.domain.people.model.Person",
                    "buildIn":false
                },
                {
                    "name":"mother",
                    "type":"iot.jcypher.samples.domain.people.model.Person",
                    "buildIn":false
                }
            ]
        },
        {
            "name":"iot.jcypher.samples.domain.people.model.PointOfContact",
            "kind":"INTERFACE"
        },
        {
            "name":"iot.jcypher.samples.domain.people.model.Subject",
            "kind":"ABSTRACT_CLASS",
            "extends":[
                "java.lang.Object"
            ],
            "fields":[
                {
                    "name":"pointsOfContact",
                    "type":"java.util.List",
                    "componentType":"iot.jcypher.samples.domain.people.model.PointOfContact",
                    "buildIn":false
                }
            ]
        },
        {
            "name":"java.lang.Enum"
        },
        {
            "name":"java.lang.Object"
        }
    ]
}
```
The returned string represents a JSON object containing the domain name and a list of domain object types. A domain object type can be either an Interface, an Abstract-Class, a concrete Class, or an Enumeration. 
***
<table style="width: 100%">
 <tr>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/Generic Domain Model">Previous</a></td>
  <td></td>
  <td><a href="/Wolfgang-Schuetzelhofer/jcypher/wiki/Transactions">Next</a></td>
  <td></td>
  <td><a href="http://wolfgang-schuetzelhofer.github.io/jcypher/toc.html">Table of Contents</a></td>
 </tr>
</table>