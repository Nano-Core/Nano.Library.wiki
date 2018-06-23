### Table of Contents
* [Summary](#summary)
* [Object Model](#object-model)
* [Inherited Actions](#inherited-actions)
* [Injected Dependencies](#injected-dependencies)
* [Model Validation](#model-validation)
* [Error Handling](#error-handling)
* [Documentation](#documentation)
* [Versioning](#versioning)
* [Content Type Negotiation](#content-type-negotiation)
* [Serialization / Deserialization](#serialization--deserialization)
* [Routing](#routing)
* [Authorization](#authorization)
* [Generic Api-Client](#generic-api-client)

*** 

### Summary
Nano includes a few base controller classes, providing derived functionality for model model validation, content-type negotiation, exception handling and more. Furthermore, deriving controllers inherit a rich set of action methods for adding, updating, deleting and querying the model implemented by the controller.

The following sections describes all the aspects gained from Nano controllers.  

***

### Object Model
The ```BaseController<TService, TEntity, TIdentity, TCriteria>``` abstract class implementation, is as shown defined by four generic type parameters. 
* ```TService```, defines the underlying implementation of the ```IService``` interface. 
* ```TEntity```, defines the entity of the controller.
* ```TIdentity```, defines the identity type used by the entity related to finding entity by a unique identifier.
* ```TCriteria```, defines the query criteria implementation related to querying the entity.  

Normally, there is no reason to derive implementations directly from the ```BaseController<TService, TEntity, TIdentity, TCriteria>```. Deriving from the ```DefaultController<MyEntity, MyQueryCriteria>```is equivalent to ```BaseController<DefaultService, TEntity, Guid, TCriteria>```, where as shown, the ```TService``` parameter is defined as ```DefaultService```, and ```TIdentity```is of type ```System.Guid```. 

##### Sample Implementation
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

In situations where only read-only actions is permitted on the model associated with a controller, Nano has the ```DefaultControllerReadOnly``` to support that. When deriving from that, only query actions are inherited.  

The complete object model and hierarchy of Nano controllers is shown below.


#### Auth Controller
* Login
* logout

#### Audit Controller
* Read-only methods

#### Home Controller
* Index
* Error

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

##### Routing
```http(s)://{host}:{port}/{path}/{app}/{controller}/{action}/{Id}```

***

### Injected Dependencies
Nano controllers has three dependencies injected into the constructor, all registered when building the application, and controller implementations may have additional dependencies injected, as needed. 
* ```ILogger```, is the interface for logging in the controller. 
* ```IService```, is the interface for get, add, update, delete and query data in the controller.
* ```IEventing```, is the interface for publishing events in the controller.

*** 

### Model Validation
When deriving a controller implementation from ```BaseController```, model validation is automatically enabled. Based on the annotations (attributes) which model properties is decorated with. When a model fails validation, a bad request with the validation errors is returned.  

Other than that, then validation isn't any different from normal.  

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

### Documentation
When documentation is enabled in the configuration file, a web-interface documenting the service, it's endpoints and it's models - is created and deployed.  

The documentation is based on [Swashbuckle.AspNetCore](https://github.com/domaindrivendev/Swashbuckle.AspNetCore).  

***

### Versioning
Pretty much as standard Net Core.  

***


### Content-Type Negotiation 
Content Type Negotiation (Json, xml, html, text) 
Xml, Json and Html Content-Type supported.  
Passing 'Accept' or 'Content-Type' in request header, will result in response of same type. Also setting querystring ?format={type} will do the same.   
Working with web interfaces, use the controllers with Content-Type = "text/html" and View() will be returned. Otherwise raw response result data will be return in Json or Xml. 
[Route("[controller]/[action]/{id}.{format?}")] https://docs.microsoft.com/en-us/aspnet/core/mvc/models/formatting

***

### Serialization / Deserialization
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

***

### Authorization
Decorate controllers and actions with ```AuthorizeAttribute```, and grant one or more of the five predefined roles permission. Alternatively, add custom policies.  

See [Security - Authorization](Security#authorization) for further details about authorization.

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