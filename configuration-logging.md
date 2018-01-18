### Logging
This section defines how the logging provider is setup.  
Default values listed, and the variables should be self-explanatory. Currently, the only supported ```Sinks``` are be ```Console```.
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