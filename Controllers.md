### Table of Contents
* [Summary](#summary)
* [Object Model](#object-model)
* [Inherited Actions](#inherited-actions)
* [Injected Dependencies](#injected-dependencies)
* [Authentication](#authentication)
* [Authorization](#authorization)
* [Model Validation](#model-validation)
* [Error Handling](#error-handling)
* [Documentation](#documentation)
* [Api Versioning](#api-versioning)
* [Custom Headers](#custom-headers)
* [Content Type Negotiation](#content-type-negotiation)
* [Serialization / Deserialization](#serialization--deserialization)
* [Generic Api-Client](#generic-api-client)

*** 

### Summary
Nano includes a few base controller classes, providing derived functionality for model model validation, content-type negotiation, exception handling and more. Furthermore, deriving controllers inherit a rich set of action methods for adding, updating, deleting and querying the model implemented by the controller.  

Additionally, Nano includes a home (default) controller, a controller for read-only access to audit data and a controller for authentication.  

The following sections describes all the aspects gained from Nano controllers.  

***

### Object Model
The ```BaseController<TService, TEntity, TIdentity, TCriteria>``` abstract class implementation, is as shown defined by four generic type parameters. 
* ```TService```, defines the underlying implementation of the ```IService``` interface. 
* ```TEntity```, defines the entity of the controller.
* ```TIdentity```, defines the identity type used by the entity related to finding entity by a unique identifier.
* ```TCriteria```, defines the query criteria implementation related to querying the entity.  

Normally, there is no reason to derive implementations directly from the ```BaseController<TService, TEntity, TIdentity, TCriteria>```. Deriving from the ```DefaultController<MyEntity, MyQueryCriteria>```is equivalent to ```BaseController<DefaultService, TEntity, Guid, TCriteria>```, where as shown, the ```TService``` parameter is defined as ```DefaultService```, and ```TIdentity```is of type ```System.Guid```. 

In situations where only read-only actions is permitted on the model associated with a controller, Nano has the ```DefaultControllerReadOnly``` to support that. When deriving from that, only query actions are inherited.  

##### Object Model Diagram
![Controller Classes](https://raw.githubusercontent.com/wiki/Nano-Core/Nano.Library/Images/Controller-Classes.png)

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

*** 

### Inherited Actions
When deriving a controller implementation from ```DefaultController<MyEntity, MyQueryCriteria>```, a rich set of action methods are inherited through the ```BaseControllerReadOnly<MyEntity, MyQueryCriteria>``` and the ```BaseControllerWriteable<MyEntity, MyQueryCriteria>``` abstract controller implementations. 

##### Routing
Routing requests to controller actions, is done using the default convention, as shown below 
* ```http(s)://{host}:{port}/{root}/{controller}/{action}/{Id?}```

##### Read-Only Actions
* ```Options (OPTIONS)```, get a http options (OPTION method can be used with all actions).
* ```Index (GET / POST)```, get a list of models (pagination, ordering).
* ```Details (GET)```, get details about a model.
* ```Details Many (POST)```, get details about many models.
* ```Query (GET / POST)```, query for many models (criteria, pagination, ordering).

##### Writable Actions
* ```Create (GET)```, get the html 'create' view.
* ```Create (POST)```, create a model.
* ```Create Many (POST)```, create many models.
* ```Edit (GET)```, get the html 'edit' view.
* ```Edit (POST / PUT)```, update a model.
* ```Edit Many (POST / PUT)```, update many models.
* ```Edit Many Query (POST / PUT)```, update many models based on a query.
* ```Delete (POST / DELETE)```, gets the html 'delete' view.
* ```Delete (POST / DELETE)```, delete a model.
* ```Delete Many (POST / DELETE)```, delete many models.
* ```Delete Many Query (POST / DELETE)```, delete many models based on a query.

***

### Injected Dependencies
Nano controllers has three dependencies injected into the constructor, all of which is registered when building the application. Derived controller implementations can add further injections as needed.  
* ```ILogger```, is the interface for logging in the controller. 
* ```IService```, is the interface for get, add, update, delete and query data in the controller.
* ```IEventing```, is the interface for publishing events in the controller.

*** 

### Authentication
When authentication has been enabled and configured, and the application is running, users authenticate in order to gain access to the controllers and their actions. Nano has a ```AuthController``` implementation, responsible for this. It contains three actions, as shown below.
* ```Login```, login the user.
* ```Logout```, logout the user.
* ```Forbidden```, access denied redirect.

Nano supports various methods of authentication as described in [Security - Authentication](security#authentication) section.  

***

### Authorization
By default, authorization to controller actions is handling by the built-in roles and policies defined by Nano. Controllers may be decorated with the ```AuthorizeAttribute```, and allow to override the default authorization and use custom defined roles and policies.

See [Security - Authorization](Security#authorization) for further details about authorization.  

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
    public virtual string[] Exceptions { get; set; }
    public virtual int StatusCode { get; set; }
}
``` 
When content type is set html, the request is redirected to ```{root}home/error/```, which displays the summary and list of errors using the Error view.

***

### Documentation
When documentation is enabled in the configuration file, a web-interface documenting the service, it's endpoints and it's models - is created and deployed.  

The documentation is based on [Swashbuckle.AspNetCore](https://github.com/domaindrivendev/Swashbuckle.AspNetCore).  

***

### Api Versioning
During application startup, Nano registers dependencies for enabling api versioning. Obviously, since most controller actions will be inherited from one or more of the base controller implementations, versioning has to be annotated in derived controller classes. Additionally, versioned action methods must be overridden in the derived controller, as the versioning would otherwise apply to all derived controller implementations.  

Besides that, versioning follows the standard Net Core approach.  

***

### Custom Headers
During application startup, Nano initializes middleware that adds custom headers to all action responses.  

The custom headers is listed below.
* ```RequestId``` (a unique trace identifier of the request, added to all logging context)
* ```Username``` (the username of the authenticated user) 

Additionally, headers related to authentication is appended as well, but may differ depending on the chosen security scheme.  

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