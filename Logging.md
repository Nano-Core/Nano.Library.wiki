All logging is handled by ```Serilog```.  
It's behavior is controlled solely through configuration in ```appsettings```.  
_Future versions of ```Nano``` might support additional providers_.  

Logging is automatically configured and initialized during application startup, and the necessary logging interfaces gets registered in the service collection.  

#### Registered Interfaces
* ```Serilog.ILogger```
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