All logging is handled by ```Serilog```.  
It's behavior is controlled solely through configuration in ```appsettings```.  

Logging is automatically configured and initialized during application startup, and the necessary logging interfaces gets registered in the service collection.  

#### Registered Interfaces
* ```Microsoft.Extensions.Logging.ILogger```
* ```Microsoft.Extensions.Logging.ILogger<>```
* ```Microsoft.Extensions.Logging.ILoggerFactory```
 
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