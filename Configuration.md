### Table of Contents
* [Summary](#summary)
* [Registration](#registration)
* [Environment](#environment)
* [Override Variables](#override-variables)
* [Custom Sections](#custom-sections)

***
 
### Summary
Configuration follows the regular .Net Core pattern, populating and instance of ```IConfiguration``` from ```appsettings.json```. Individual configuration settings may be overridden from either environmental variables or command-line parameters, as detailed later.  

The configuration is divided into several sections, each controlling the behavior of different parts of Nano. The structure and properties of each section matches an options implementation in code, which is initialized and populated in start-up. Most settings comes with default values, and may be omitted. Though, for improved clarity of the configuration, it's recommended to include them anyway.  


The configuration using ```appsettings.{environment}.json```.  
The environment is determined by the value of ```$ENV:ASPNETCORE_ENVIRONMENT```. Defaults to "Development".  
 
It's divided into four sections - App, Data, Logging and Eventing. An object model translates to the structure for each section, and all are registered as dependencies during startup, thus available to be injected in your application, if needed.

Each section and their variables are described in detail, in [Appendix - App Settings](app-settings).

***

### Registration
When initializing the application, the```IConfiguration``` interface is registered as a dependency, as well as all object models for all Nano configuration sections.  

##### Config Manager
Nano comes with a static ```ConfigManager``` implementation. Since all dependencies are registered for later injection, it's purpose is mainly for accessing the instance of ```IConfiguration``` internally by Nano, throughout application startup.  

The ```ConfigManager``` defines a property holding the application environment and the base application path.  

***

### Environment
Nano does neither operate with any environment specific configuration, nor has any environment specific behavior. Everything is controlled by defining environment specific configuration files, ```appsettings.{environment}.json```.  

If differentiation of environment in code is required, the usual environmental variable: ```ASPNETCORE_ENVIRONMENT``` is available. It's recommended to keep the code environment neutral, and handle differences in configuration and in the deployment pipeline.  

*** 

### Override Variables
Configuration variables from ```appsettings.json``` may be overridden.  

This can be accomplished by parsing command-line arguments or setting environmental variables, having the same path|name as the corresponding variable in the file.  

The order of which the different ways of specifying configuration variables is traversed. The later overrides the former.
1. App Settings
2. Command-Line Arguments
3. Environmental Variables

***

### Custom Sections
Extending the configuration and adding custom sections, obtaining the same registration and behavior as the existing Nano sections, is straight forward.  

Nano provides the ```IServiceCollection``` extension method ```.AddOptions<TOption>(...)```, registering the dependency of a custom configuration section. The ```TOption``` generic type paramter, defines the object model, the section will be deserialized into.  

##### Sample Implementation
First, implement an options model.
```csharp
public class MyOptions
{
    // Properties...
}
```
Second, add a section to ```appsetings.json```, matching the structure of the options model above.
```json
{
    "MySection": {
    }
}
```
Last, register the dependency in ```Program.Main()```, passing section name.
```csharp
.ConfigureServices(x =>
{
    x.AddConfigOptions<MyOptions>("mySection");
})
```

##### Registered dependencies
* ```MyOptions```
* ```IOptions<MyOptions>```

***