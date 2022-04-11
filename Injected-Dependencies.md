### Table of Contents
* [Nano Dependencies](#nano-dependencies)
* [System Dependencies](#system-dependencies)

***

### Nano Dependencies
The following dependencies are registered by Nano during application startup, and available for injection throughout the application.

* ```Nano.App.AppOptions```
* ```Nano.App.BaseApplication```
* ```Nano.App.DefaultApplication```
* ```Nano.App.Interfaces.IApplication```
* ```Nano.App.StartUp.Tasks.BaseStartUpTask```
* ```Nano.Data.DataOptions```
* ```Nano.Data.BaseDbContext```
* ```Nano.Data.BaseDbContextFactory```
* ```Nano.Data.DefaultDbContext```
* ```Nano.Data.DefaultDbContextFactory```
* ```Nano.Data.Interfaces.IDataProvider```
* ```Nano.Logging.LoggingOptions```
* ```Nano.Logging.Interfaces.ILoggingProvider```
* ```Nano.Eventing.EventingOptions```
* ```Nano.Eventing.Interfaces.IEventing```
* ```Nano.Eventing.Interfaces.IEventingProvider```
* ```Nano.Eventing.Interfaces.IEventingHandler<>```
* ```Nano.Repository.Interfaces.IRepository```
* ```Nano.Repository.Interfaces.IRepositorySpatial```
* ```Nano.Repository.BaseRepository```
* ```Nano.Repository.BaseRepositorySpatial```
* ```Nano.Repository.DefaultRepository```
* ```Nano.Repository.DefaultRepositorySpatial```
* ```Nano.Security.SecurityOptions```
* ```Nano.Services.Interfaces.IService```
* ```Nano.Services.Interfaces.IServiceSpatial```
* ```Nano.Web.Middleware.ExceptionHandlingMiddleware```
* ```Nano.Web.Middleware.HttpRequestIdentifierMiddleware```
* ```Nano.Web.Middleware.HttpRequestUserMiddleware```
* ```Nano.Web.WebOptions```
* ```Nano.Web.WebApplication```
* ```Nano.Console.ConsoleOptions```
* ```Nano.Console.ConsoleApplication```
* ```Nano.Console.Workers.BaseWorker```

***

### System Dependencies
Inspect the ```IServiceCollection``` for details about the dependencies registered by .NET Core and included packages.  

***
