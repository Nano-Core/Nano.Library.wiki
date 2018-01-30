
Nano registers logging dependencies for the logging provider, and all logging is achieved through the registered interfaces ```ILogger``` and ```ILogger<T>```.  

#### Table of Contents
* **[Summary](#summary)**
* **[Configuration](#configuration)**
* **[Logging Provider](#dependency-logging-provider)**
* **[Dependency Injection](#dependency-injection)**

*** 

### Summary

*** 

### Configuration
The ```Logging``` section of the configuration defines the behavior related of logging.  
The section is serialized into an instance of ```LoggingOptions```, and injected as dependency during startup, thus available for injection throughout the application.  

See **[Appendix - App Settings - Logging](app-settings-logging)** for details about the section and the meaning of the variables.  

This ```Logging``` section defines the behavior and severity of logging in the application.  

##### Logging Section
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