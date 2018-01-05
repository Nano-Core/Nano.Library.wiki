Nano configuration is defined through the standard .NET Core configuration file (```appsettings.json```).  
The majority of variables is associated with a default, and may be omitted. It's recommended to keep all variables, for added clarity within configuration. Variables may be overridden, by use of environmental variables. Defining an environmental variable having the same path|name, as the config file counterpart, will override it's value. 

When building the ```WebHost```, the configuration is initialized and config option dependencies registered.  
When invoking ```ConfgureApp<MyApplication>()``` in the ```Main()``` method of ```program.cs```, as explained in the [[Application]] page, the  ```appsettings.json``` is loaded into an instance of ```IConfiguration```, and services related to configuration are registered - ready to be injected throughout the application.  

### Sections
The config definition is grouped into sections, as described below.  
A complete sample can be found [[here](https://github.com/Nano-Services/Nano/blob/master/appsettings.default.json)].  

#### App
The app section defines application related settings.  
Default values listed.  Only value that should be specified is ```Name```, which is used as part of routing and documentation.  

Application middleware, hosting, documentation and versioning are among the areas configured from the app section.
```json
{
  "App": {
    "Name": null,
    "Version": "1.0.0",
    "Description": null,
    "TermsUrl": null,
    "LicenseUrl": null,
    "Cultures": {
      "Default": "en-US",
      "Supported": [
        "en-US"
      ]
    },
    "Hosting": {
      "Ports": [
        80, 
        5000
      ],
      "Path": "app"
    },
    "Switches": {
      "EnableSession": true,
      "EnableDocumentation": true,
      "EnableGzipCompression": true,
      "EnableHttpContextLogging": true,
      "EnableHttpContextIdentifier": true,
      "EnableHttpContextLocalization": true
    }
  }
}
```  
#### Data
This section defines the behavior of data storage in the application. Default values listed, except for ```ConnectionString``` that shows a template. Any valid connection-string is accepted.
```json
{
  "Data": {
    "BatchSize": "25",
    "UseMemoryCache": true,
    "ConnectionString": "Server=mysql;Database=myDb;Uid=myUser;Pwd=myPassword"
  }
}
```
#### Logging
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
#### Eventing
This section defines the behavior of message queuing.  
The current supported providers are ```RabbitMQ```.

```json
{
  "Eventing": {
    "Host": "rabbitmq",
    "VHost": "/",
    "Port": 5672,
    "AuthenticationCredential": {
      "Username": "myUser",
      "Password": "myPassword",
      "Token": null
    },
    "UseSsl": false,
    "Timeout": 30,
    "Heartbeat": 10
  }
}
```





Configuration future 

Allow for DefaultApplication using different IConfiguraton implementations. So that changed that wont result in manually having to configure Nano, as DefaultApplication cant be used as base class, but BaseApplication must be used. Not good. 
