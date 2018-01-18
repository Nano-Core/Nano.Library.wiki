All logging is handled by ```Serilog```.  
It's behavior is controlled solely through configuration in ```appsettings```.  

Logging is automatically configured and initialized during application startup, and the necessary logging interfaces gets registered in the service collection.  

#### Registered Interfaces
* ```Microsoft.Extensions.Logging.ILogger```
* ```Microsoft.Extensions.Logging.ILogger<>```
* ```Microsoft.Extensions.Logging.ILoggerFactory```
 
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




Additionally, the static ```Serilog.Log.Logger``` implementation is registered as well.  

#### Configuration
```json
{
  "Logging": {
    "LogLevel": "Debug",
    "Sinks": [
      "Console"
    ],
    "LogLevelOverrides": 
    [
        {
          "Namespace": "System",
          "LogLevel": "Debug"
        }
      ]
  }
}
```
#### Dependency Injection
```csharp
.ConfigureServices(x =>
{
    x.AddLogging<SerilogProvider>(); // Logging Provider
})
```