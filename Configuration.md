### Table of Contents
* [Summary](#summary)
* [Registration](#registration)
* [Override Variables](#override-variables)
* [Custom Sections](#custom-sections)

***
 
### Summary
The configuration using ```appsettings.{environment}.json```.  
The environment is determined by the value of ```$ENV:ASPNETCORE_ENVIRONMENT```. Defaults to "Development".  
 
It's divided into four sections - App, Data, Logging and Eventing. An object model translates to the structure for each section, and all are registered as dependencies during startup, thus available to be injected in your application, if needed.

The majority of variables are associated with a default value, and may be omitted. For improved clarity of the configuration, it's recommended to keep them.  

**Each section and their variables are described in detail, in [Appendix - App Settings](app-settings).**

***

### Registration
When initializing the application, the```IConfiguration``` interface is registered as a dependency, as well as all object models for all Nano configuration sections.  

##### Config Manager
Nano comes with a static ```ConfigManager``` implementation. Since all dependencies are registered for later injection, it's purpose is mainly for accessing the instance of ```IConfiguration``` internally by Nano, throughout application startup.  

The ```ConfigManager``` defines a property holding the application environment and the base application path.  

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