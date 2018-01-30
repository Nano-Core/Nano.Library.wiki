Nano implements the normal .Net Core logging interfaces.  

#### Table of Contents
* **[Summary](#summary)**
* **[Configuration](#configuration)**
* **[Logging Provider](#dependency-logging-provider)**
* **[Dependency Injection](#dependency-injection)**

*** 

### Summary
Nano registers the interfaces ```ILogger``` and ```ILogger<T>``` during application startup. 

The ```ILoggingProvider``` is registered during startup, and the implementing type defines the logging provider used in the application.  

*** 

### Configuration
The ```Logging``` section of the configuration defines the behavior and severity of logging in the application.  

The section is serialized into an instance of ```LoggingOptions```, and injected as dependency during startup, thus available for injection throughout the application.  

See **[Appendix - App Settings - Logging](app-settings-logging)** for details about the section and the meaning of the variables.  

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

***

### Logging Provider
Nano provides several logging providers (and more added on request), so usually there is no need to implement a custom data provider for your application.  

Logging providers implements the interface ```ILoggingProvider```. It contains a single method ```Configure(...)```, that is responsible for handling any configuration and setup required for the logging provider.  

The logging providers currently supported by Nano, can be referenced in the **[Appendix - Supported Providers](supported-providers)**.  

*** 

### Logging Configuration
The logging provider must be registered as dependencies.
Invoke the method .AddLogging<TProvider>(), using the logging provider implementation as generic type parameters.

##### Sample Implementation
```csharp
.ConfigureServices(x =>
{
    x.AddLogging<SerilogProvider>();
})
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