Logging section of ```appsettings.json```, and description of variables.  
Default values listed.  

***

### Section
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

***
