### Table of Contents
* [Summary](#summary)
* [Object Model](#object-model)
* [Injected Dependencies](#injected-dependencies)
* [Inherited Actions](#inherited-actions)
* [Documentation Generation](#documentation-generation)
* [Request Localization](#request-localization)
* [Serialization](#serialization)
* [Content Type Negotiation](#content-type-negotiation)
* [Error Handling](#error-handling)
* [Model Validation](#model-validation)
* [Publishing Events](#model-validation)
* [Routing](#routing)
* [Authorization](#authorization)
* [Generic Api-Client](#generic-api-client)

*** 

### Summary
Nano ships with a set of base controller classes, from which among other model validation, content-type negotiation (request / response), exception handling and more can be inherited.  

***

### Object Model
The ```BaseController<TService, TEntity, TIdentity, TCriteria>``` abstract class implementation, is as shown defined by four generic type parameters. 
* ```TService```, defines the underlying implementation of the ```IService``` interface. 
* ```TEntity```, defines the entity of the controller.
* ```TIdentity```, defines the identity type used by the entity related to finding entity by a unique identifier.
* ```TCriteria```, defines the query criteria implementation related to querying the entity.  

Read-only and writable controller classes also available...  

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

### Inherited Actions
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

***

### Documentation Generation
- Swagger adds all embedded xml files in a dll.
- And for all assemblies containing types deriving from BaseController. 
- Also adds models assembly by convention.

***

### Request Localization

***

### Serialization
When passing requests with entities as json body, they are deserialized, but remain disconnected from the data context. That means passing a nested navigational reference, always result in that entity being created, and set as foreign-key reference on it's parent. Setting the foreign-key, simply requires setting the shadow property of the reference, ```{PropertyName}Id```. It's recommended to use the controller actions atomically (if possible).  

When a response is returned to the caller, no nested references is serialized. Instead, the same shadow property is set and serialized.

Use shadow properties to pass references for models being sent  to controllers as json. 


```csharp
var settings = new JsonSerializerSettings
{
    NullValueHandling = NullValueHandling.Ignore,
    ReferenceLoopHandling = ReferenceLoopHandling.Ignore,
    PreserveReferencesHandling = PreserveReferencesHandling.None,
    ContractResolver = new EntityContractResolver()
};
```

TODO:
* Serialization of request and response for Enumerables (Collections) deriving from Ientity  
* Serialization of request and response for IentityIdentity<>


***

### Content Type Negotiation 
Content Type Negotiation (Json, xml, html, text) 
Xml, Json and Html Content-Type supported.  
Passing 'Accept' or 'Content-Type' in request header, will result in response of same type. Also setting querystring ?format={type} will do the same.   
Working with web interfaces, use the controllers with Content-Type = "text/html" and View() will be returned. Otherwise raw response result data will be return in Json or Xml. 
[Route("[controller]/[action]/{id}.{format?}")] https://docs.microsoft.com/en-us/aspnet/core/mvc/models/formatting

***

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

***

### Model Validation

***

### Routing
```http(s)://{host}:{port}/{path}/{app}/{controller}/{action}/{Id}```

***

### Home Controller
* Index
* Error
* Ping
* Options
* Version
* Language

### Audit Controller
...

***

### Authorization
...

***




### Table of Contents
* [Summary](#summary)
* [Conventions](#conventions)

*** 

### Generic Api-Client
Nano contains a generic facade implementation for accessing controller endpoints.  
 
The abstract ```BaseApi``` implementation requires an ```ApiConnect``` passed to it's constructor when initializing. Deriving an implementation, passing the correct api connection properties to the base constructor, allows the concrete api to have a parameterless constructor and be injected into constructors of dependent classes.  

All derived implementations of ```BaseApi``` will automatically be registered in the service collection, and available for dependency injection.  

Basic methods for finding, querying, adding, deleting and updating are inherited.  

##### Sample Implementation
```csharp 
public class MyApi : BaseApi 
{ 
     public MyApi() : base(MyApi.Connect) 
     {   
     
     } 
} 
``` 

##### Conventions
```Nano.Api``` supports resolving ```ApiConnect``` by convention, eliminating the need to build concrete derived implementations of ```BaseApi``` for all controllers of a micro-service.

***