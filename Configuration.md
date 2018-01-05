Nano configuration is defined through the standard .NET Core configuration file (```appsettings.json```), and can be overridden fully or partially by use of environmental variables. When the application is started, the configuration is initialized and dependencies registered.

### Config Definition
As mentioned, the configuration is loaded from the ```appsettings.json```.  
Defining an environmental variable with the same name, as the config file counterpart, will basically override the defined value. Most values is initialized with default values, omitting one or more values from the file, will result in default initialization.  

The config definition consists of different sections, described in the sections below.  
A full sample can be found [[here]].

#### App
The app section defines application related settings (default values listed).
```json
{
  "App": {
    "Name": "MyApplication",
    "Version": "1.0.0",
    "Description": null,
    "TermsUrl": null,
    "LicenseUrl": null,
    "Cultures": {
      "Default": "en-US",
      "Supported": [
        "da-DK",
        "en-US"
      ]
    },
    "Hosting": {
      "Port": 5000
      "Path": "app",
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

### Config Initialization
When invoking ```ConfgureApp<MyApplication>()``` in the ```Main()``` method of ```program.cs```, as explained in the [[Application]] section, the  ```appsettings.json``` is loaded into ```IConfiguration of the application, and services are registered, ready for dependency injection.  

The following areas are configured:
```csharp
.ConfigureServices(x =>
{
    x.AddApp(configuration);
    x.AddData(configuration);
    x.AddConfig(configuration);
    x.AddLogging(configuration);
    x.AddEventing(configuration);
})
```




Configuration future 

Allow for DefaultApplication using different IConfiguraton implementations. So that changed that wont result in manually having to configure Nano, as DefaultApplication cant be used as base class, but BaseApplication must be used. Not good. 
