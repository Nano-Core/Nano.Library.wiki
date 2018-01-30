The following interfaces are registered in Nano, and available for injection through-out the application.

#### Nano Dependencies
* ```Nano.App.AppOptions```
* ```Nano.App.Interfaces.IApplication```
* ```Nano.Data.DataOptions```
* ```Nano.Data.BaseDbContext```
* ```Nano.Data.Interfaces.IDataProvider```
* ```Nano.Logging.LoggingOptions```
* ```Nano.Logging.Interfaces.ILoggingProvider```
* ```Nano.Eventing.EventingOptions```
* ```Nano.Eventing.Interfaces.IEventing```
* ```Nano.Eventing.Interfaces.IEventingProvider```
* ```Nano.Eventing.Interfaces.IEventingHandler<>```
* ```Nano.Services.Interfaces.IService```
* ```Nano.Services.Interfaces.IServiceSpatial```
* ```Nano.Services.Data.DefaultDbContext```
* ```Nano.Web.Controllers.HomeController```
* ```Nano.Web.Middleware.HttpContentTypeMiddleware```
* ```Nano.Web.Middleware.HttpLoggingContextMiddleware```
* ```Nano.Web.Middleware.HttpExceptionHandlingMiddleware```
* ```Nano.Web.Middleware.HttpRequestIdentifierMiddleware```  



#### Nano Dependencies
* The ```IApplication``` interface is registered to resolve to the application implementation.
* The ```IConfiguration``` interface is registered as a singleton dependency, and all sections is loaded into to different types of config option instances, that gets registered as dependencies as well.  
* The ```IService``` interface is registered to resolved to the ```DefaultService``` implementation, and like-wise the ```IServiceSpatial``` interface to the ```DefaultServiceSpatial```.  
* The ```BaseDbContext``` is resolves to ```DefaultDbContext``` implementation, optionally overridable by a specific provider injection, resulting in both  ```BaseDbContext``` and ```DefaultDbContext``` resolving to that. Optionally, the data context may be configured to use distributed memory cache, if enabled in configuration.  
* The ```IEventing``` is defaulted to resolve using ```NullEventing```, meaning disabling eventing. Optionally overridable by a specific type injection.  



  ```csharp
  var settings = new JsonSerializerSettings
  {
      NullValueHandling = NullValueHandling.Ignore,
      ReferenceLoopHandling = ReferenceLoopHandling.Ignore,
      PreserveReferencesHandling = PreserveReferencesHandling.None,
      ContractResolver = new DefaultEntityContractResolver()
  };
  ```




Service Dependencies
Many application parts belonging to both Nano and to various third-party service providers, gets injected and configured when the application is being defined and built.  
* Api Client (rpc), ```.AddApi()```.
* Session Management, ```.AddSession()```.
* Version Management, ```.AddVersioning()```.
* Documentation Generation (Swagger), ```.AddDocumentation()```.
* Static Files, ```.UseStaticFiles()```.
* Response Compression (gzip), ```.AddGzipCompression()``` and ```.UseResponseCompression()```.
* Exception Handling, ```.AddHttpExceptionHandlingMiddleware()```.
* Http Forward Headers, ```.UseForwardedHeaders()```.
* Http Cross-Origin Resource Sharing (CORS), ```.AddCors()```.
* Http Context Logging , ```.AddHttpContextLoggingMiddleware()```.
* Http Request Identifier, ```.AddHttpRequestIdentifierMiddleware()```.
* Http Content Type Negotiation, ```.AddHttpContentTypeMiddleware()```.  
  Supported formats: ```json``` - ```html``` - ```xml``` - ```text```.
* Http Request / Response Localization, ```.UseRequestLocalization()```, ```.AddLocalization()```.
* Mvc Route Mapping (default), ```.MapRoute(...)``` - ```/{controller=Home}/{action=Index}/{id?}```.
* Mvc Entity Identity Json Serializer, ```DefaultEntityContractResolver```.
* Mvc Query Criteria Model Binder Provider, ```QueryModelBinderProvider```. Model binding for ```Query<TCriteria>```.
* Additional application parts, services, components and assembly defined dependencies.  

