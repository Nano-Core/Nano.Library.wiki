The configuration in Nano, is managed through ```appsettings.{environment}.json```.  

#### Table of Contents
* **[Summary](#summary)**
* **[Custom Sections](#custom-sections)**

***
 
### Summary
The configuration is divided into four sections - App, Data, Logging and Eventing. An object model translates to the structure for each section, and are all registered as dependencies during startup, thus available to be injected in your application, if needed.

The majority of variables are associated with a default value, and may be omitted. For improved clarity of the configuration, it's recommended to keep them.  

Variables may be overridden, by the use of command-line arguments or environmental variables, using the same path|name. 
The order is as follows:
* App Settings
* Command-Line Arguments
* Environmental Variables

Each section and their variables are described in detail, in **[Appendix - App Settings](app-settings)**.

***

### Custom Sections
Extending the configuration and adding custom sections, obtaining the same registration and behavior as the existing Nano sections, is straight forward. Nano provides the ```IServiceCollection``` extension method ```.AddOptions<TOption>(...)```, registering the dependency of a custom configuration section. The ```TOption``` generic type paramter, defines the object model, the section will be deserialized into.  

##### Sample
First, the object model.
```csharp
public class MyOptions
{
    // Properties...
}
```
Second, register the dependency.
```csharp
.ConfigureServices(x =>
{
    x.AddOptions<MyOptions>("mySection");
})
```

***