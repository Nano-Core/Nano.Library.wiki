### Table of Contents
* [Nano Dependencies](#nano-dependencies)
* [System Dependencies](#system-dependencies)

***

### Nano Dependencies
The following dependencies are registered by Nano during application startup, and available for injection throughout the application.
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
* ```Nano.Web.Middleware.HttpExceptionHandlingMiddleware```
* ```Nano.Web.Middleware.HttpRequestIdentifierMiddleware```

***

### System Dependencies
Inspect the ```IServiceCollection``` for details about the dependencies registered by .NET Core and included packages.

***
