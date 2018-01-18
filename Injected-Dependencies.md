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


  ```csharp
  var settings = new JsonSerializerSettings
  {
      NullValueHandling = NullValueHandling.Ignore,
      ReferenceLoopHandling = ReferenceLoopHandling.Ignore,
      PreserveReferencesHandling = PreserveReferencesHandling.None,
      ContractResolver = new DefaultEntityContractResolver()
  };
  ```