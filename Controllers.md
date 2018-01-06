Nano controllers are groups of actions, accessible through http(s).  

The ```BaseController<TService, TEntity, TIdentity, TCriteria>``` abstract class implementation, is as shown defined by four generic type parameters. 
* ```TService```, defines the underlying implementation of the ```IService``` interface. 
* ```TEntity```, defines the entity of the controller.
* ```TIdentity```, defines the identity type used by the entity related to finding entity by a unique identifier.
* ```TCriteria```, defines the query criteria implementation related to querying the entity.  

The implementation also contains a number of methods for managing the entity, as shown further below.

Normally, controllers would not need to be derived directly from the ```BaseController<TService, TEntity, TIdentity, TCriteria>``` implementation, but instead from ```DefaultController<MyEntity, MyQueryCriteria>```, as shown below. This would use the ```DefaultService``` implementation, and expect identifiers of entities to be of type ```System.Guid```.  

```csharp 
using Microsoft.Extensions.Logging;
using Nano.Eventing.Interfaces;
using Nano.Services.Interfaces;
using Nano.Web.Controllers;
using Org.Service.Models;
using Org.Service.Models.Criterias;

namespace Org.Service.Controllers
{
    public class MyController : DefaultController<MyEntity, MyQueryCriteria>
    {
        public MyController(ILogger logger, IService service, IEventing eventing)
            : base(logger, service, eventing)
        { }
    }
}
```
#### Injected Dependencies


#### Inherited Actions
* Index (GET / POST)
* Details (GET / POST)
* Query (GET / POST)
* Create (GET)
* Create (POST)
* Creates (POST) 
* Edit (GET)
* Edit (POST)
* Edits (POST)
* Delete (POST / DELETE)
* DeleteConfirm (POST / DELETE)
* DeleteConfirms (POST / DELETE)


Use shadow properties to pass references for models being sent  to controllers as json. 


Content Type Negotiation (Json, xml, html, text) 

Xml, Json and Html Content-Type supported. 

Passing 'Accept' or 'Content-Type' in request header, will result in response of same type. Also setting querystring ?format={type} will do the same. 

Working with web interfaces, use the controllers with Content-Type = "text/html" and View() will be returned. Otherwise raw response result data will be return in Json or Xml. 

