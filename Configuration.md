Nano configuration is defined through the .NET Core configuration file - ```appsettings.json```.  

#### Table of Contents
* **[Summary](configuration#summary)**
* **[Custom Sections](configuration#custom-sections)**

***
 
### Summary
The majority of variables is associated with a default, and may be omitted. It's recommended to keep all variables, for added clarity within configuration. Variables may be overridden, by use of environmental variables. Defining an environmental variable having the same path|name, as the config file counterpart, will override it's value. Can also be overridden by command-line arguments.

When building the ```WebHost```, the configuration is initialized and config option registered.  
When invoking ```ConfgureApp<MyApplication>()``` in the ```Main()``` method of ```program.cs```, as explained in the [[Application]] page, the  ```appsettings.json``` is loaded into an instance of ```IConfiguration```, and services related to configuration are registered - ready to be injected throughout the application.  

For a complete configuration sample, see [Appendix: appsettings.json](app-settings).

***

### Custom Sections
Extending the ```appsettings.json``` with custom sections and settings, is straight forward.  

First, implement the object model corresponding to the section structure, as shown below.
```csharp
public class MyOptions
{
    // Properties...
}
```
Next, during startup, invoke the extension method ```IServiceCollection.AddOptions<MyOptions>(...)```. Pass the name of the section, and notice how the object model implementation is used as the generic type parameter. 
```csharp
using Microsoft.AspNetCore.Hosting;
using Nano.App;
using Nano.App.Extensions;

namespace Org
{
    public class Program
    {
        public static void Main()
        {
            DefaultApplication
                .ConfigureApp<MyApplication>()
                .ConfigureServices(x =>
                {
                    x.AddOptions<MyOptions>("mySection");
                })
                .Build()
                .Run();
        }
    }
}
```
Now, the config section is mapped to ```MyOptions```, and will be populated from the section in the configuration, when application is initialized.

***