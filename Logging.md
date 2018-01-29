Nano registers logging dependencies for the logging provider, and all logging is achieved through the registered interfaces ```ILogger``` and ```ILogger<T>```.  

#### Table of Contents
* **[Summary](logging#summary)**
* **[Config](logging#config)**

*** 

### Summary

*** 

### Config
This ```Logging``` section defines the behavior and severity of logging in the application.  

The section of the configuration is loaded into and instance of ```DataOptions```, and added as singleton dependency in the ```IServiceCollection``` during application initialization.  

The ```Logging``` section of the ```appsettings.json``` configuration file is shown below.  
Default values listed, except for ```Sinks``` and ```LogLevelOverrides``` which both defaults to empty array.
```json
"Logging": {
  "LogLevel": "Information",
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
```
**```LogLevel```**  
The minimum severity of which logging is performed.  
Allowed values include: ```Fatal```, ```Error```, ```Warning```, ```Information``` and ```Debug```.  

**```Sinks```**  
Array of sinks.  
Only ```Console``` is currently supported.  

**```LogLevelOverrides```**  
Array of ```Namespace``` and ```LogLevel``` pairs, overridding the default minimum severity within namespace.  
* **```Namespace```** The namespace.  
* **```LogLevel```**  the log-level override for the namespace.  


### Logging Provider
Next, choose an implementation of ```ILoggingProvider```.  
The interface contains a single method ```Configure(...)```, responsible for building the configuration required for the logging provider implementation.  

Nano currently supports the following provider types:
* ```SerilogProvider```

*** 

### Logging Configuration
Last, the logging provider must be registered as a dependency.  

The sample below, shows how the ```Main()``` of ```program.cs``` should look, when using ```SerilogProvider``` as logging provider.  

**WARNING**: The order of which provider dependencies gets configured, influences service availability during application initialization. It's recommended to follow the guide-lines described in [Provider Registration Order](Providers#provider-registration-order).  
```csharp
using Microsoft.AspNetCore.Hosting;
using Nano.App;
using Nano.App.Extensions;
using Nano.Logging.Providers.Serilog;

namespace Org
{
    public class Program
    {
        public static void Main()
        {
            BaseApplication
                .ConfigureApp<MyApplication>()
                .ConfigureServices(x =>
                {
                    x.AddLogging<SerilogProvider>();
                })
                .Build()
                .Run();
        }
    }
}
```

*** 

### Logging Dependencies
When configuring the logging dependencies, the following interfaces are registered in the ```IServiceCollection```, and may be injected into constructors and other members.
* ```Nano.Logging.LoggingOptions```
* ```Microsoft.Extensions.Logging.ILogger```
* ```Microsoft.Extensions.Logging.ILogger<>```
* ```Microsoft.Extensions.Logging.ILoggerFactory```
* ```Nano.Logging.Interfaces.ILoggingProvider```

For a full list of supported dependencies, see [Appendix: Injected Dependencies](injected-dependencies).

*** 