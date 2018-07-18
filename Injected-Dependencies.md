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
* ```Nano.Data.DefaultDbContext```
* ```Nano.Data.Interfaces.IDataProvider```
* ```Nano.Logging.LoggingOptions```
* ```Nano.Logging.Interfaces.ILoggingProvider```
* ```Nano.Eventing.EventingOptions```
* ```Nano.Eventing.Interfaces.IEventing```
* ```Nano.Eventing.Interfaces.IEventingProvider```
* ```Nano.Eventing.Interfaces.IEventingHandler<>```
* ```Nano.Security.SecurityOptions```
* ```Nano.Services.Interfaces.IService```
* ```Nano.Services.Interfaces.IServiceSpatial```
* ```Nano.Services.Data.DefaultDbContext```
* ```Nano.Web.Middleware.ExceptionHandlingMiddleware```
* ```Nano.Web.Middleware.HttpRequestIdentifierMiddleware```
* ```Nano.Web.Middleware.HttpRequestUserMiddleware```
* ```Nano.Web.WebOptions```
* ```Nano.Console.ConsoleOptions```
***

### System Dependencies
Inspect the ```IServiceCollection``` for details about the dependencies registered by .NET Core and included packages.  

When enabling debug logging, Nano logs all dependencies registered during startup. Consult that log statement for further details dependencies not directly related to Nano.  

***
