This ```Logging``` section defines the behavior and severity of logging in the application.  

The section of the configuration is loaded into and instance of ```DataOptions```, and added as singleton dependency in the ```IServiceCollection``` during application initialization.  

### Variables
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

### Config Section
The ```Logging``` section of the ```appsettings.json``` configuration file is shown below.  
Default values listed, except for ```Sinks``` and ```LogLevelOverrides``` which both defaults to empty array.
```json
{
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
}
```