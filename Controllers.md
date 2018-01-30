### Table of Contents
* [Summary](#summary)
* [Home Controller](#home-controller)
* [Model Controller](#model-controller)
* [Documentation Generation](#documentation-generation)
* [Summary](#summary)
* [Summary](#summary)

Request
- Localization
- Deserialization
- Model Validation

Response
- Error handling
- Serialization


*** 

### Summary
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

*** 

### Injected Dependencies
Nano controllers has three dependencies injected into the constructor, all registered when building the application, and controller implementations may have additional dependencies injected, as needed. 
* ```ILogger```, is the interface for logging in the controller. 
* ```IService```, is the interface for get, add, update, delete and query data in the controller.
* ```IEventing```, is the interface for publishing events in the controller.

*** 

#### Inherited Actions
Deriving a controller from ```DefaultController<MyEntity, MyQueryCriteria>``` or ```BaseController<TService, TEntity, TIdentity, TCriteria>```, enriches the implementation with the following actions.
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

#### Requests
Use shadow properties to pass references for models being sent  to controllers as json. 



#### Serialization
When passing requests with entities as json body, they are deserialized, but remain disconnected from the data context. That means passing a nested navigational reference, always result in that entity being created, and set as foreign-key reference on it's parent. Setting the foreign-key, simply requires setting the shadow property of the reference, ```{PropertyName}Id```. It's recommended to use the controller actions atomically (if possible).  


When a response is returned to the caller, no nested references is serialized. Instead, the same shadow property is set and serialized.
Content Type Negotiation (Json, xml, html, text) 
Xml, Json and Html Content-Type supported.  
Passing 'Accept' or 'Content-Type' in request header, will result in response of same type. Also setting querystring ?format={type} will do the same.   
Working with web interfaces, use the controllers with Content-Type = "text/html" and View() will be returned. Otherwise raw response result data will be return in Json or Xml. 


MAKE JSON REQUEST / RESPONSE EXAMPLES
Document how to use shadow properties 

#### Home Controller

        /// Index.
        public virtual IActionResult Index() // return Ok();

        /// Error.
        Error([FromRoute][FromQuery]string code) // return View(code)

        /// Ping.
        [HttpGet] [ActionName("Ping")] public virtual IActionResult GetPing() // return Ok();

        /// Get Options.
        [HttpOptions] ActionName("Options")] GetOptions() // return Ok();

        /// Get Version. Returns the Api version requested.
        [HttpGet] [ActionName("Version")] GetVersion() // this.Ok(this.HttpContext.GetRequestedApiVersion())

        /// Sets the language of the consumer.
        [HttpGet] [HttpPost] [ActionName("Language")] SetLanguage([FromQuery][FromHeader(Name = "Accept-Language")][Required]string code, string returnUrl)


### Routing 
Controller Routing
Base Route: ```http(s)://{host}:{port}/{path}/{app}/{controller}/{action}/{Id}```
//[Route("[controller]/[action]/{id}.{format?}")] https://docs.microsoft.com/en-us/aspnet/core/mvc/models/formatting

### Documentation Generation

### Model State Validation


### Localization

### Error Handling
Error handling for json and xml content types, results in a Error response. The object model for the response looks like this.
```csharp
public class Error
{
    public virtual string Summary { get; set; }
    public virtual string[] Errors { get; set; } = new string[0];
}
``` 
When content type is html, the request is redirected to ```home/error/```, which displays the summary and list of errors using the Error view.
