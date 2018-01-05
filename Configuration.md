Nano configuration is defined through the standard .NET Core configuration file (```appsettings.json```).  
Most config values has default values set, omitting one or more variables from the file, triggers default value initialization.  
Values can be overridden individually, by use of environmental variables. Defining an environmental variable with the same name, as the config file counterpart, will override it's value. 

When the application is built, the configuration is initialized and config option dependencies registered.  
When invoking ```ConfgureApp<MyApplication>()``` in the ```Main()``` method of ```program.cs```, as explained in the [[Application]] wiki page, the  ```appsettings.json``` is loaded into ```IConfiguration``` instance, and services are registered - ready to be injected throughout the application.  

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

### Config Sections
The config definition is grouped into sections, as described below.  
A complete sample can be found [[here](https://github.com/Nano-Services/Nano/blob/master/appsettings.default.json)].  

#### App Section
The app section defines application related settings (default values listed).  
Application middleware, hosting, documentation and Versioning are among the areas configured from the app section.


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
      "Port": 5000,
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





Configuration future 

Allow for DefaultApplication using different IConfiguraton implementations. So that changed that wont result in manually having to configure Nano, as DefaultApplication cant be used as base class, but BaseApplication must be used. Not good. 
