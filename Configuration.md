Nano configuration is defined through the standard .NET Core configuration file, and can be overridden fully or partially through environmental variables.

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

### Config Definition
As mentioned, the configuration is loaded from the ```appsettings.json```.  
Defining an environmental variable with the same name, as the config file counterpart, will override it's value.  

Most values is initialized with default values, omitting one or more values from the file, will result in default initialization.  

The config definition consists of different sections, described in the following.  
A full sample can be found [[here]].

### App

### Data

### Config

### Logging

### Eventing





the ```appsettings```

