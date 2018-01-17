Next, the entry point of the application.  
Replace the contents of the ```program.cs``` file, with the following.
```csharp
using Microsoft.AspNetCore.Hosting;
using Nano.App;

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
                    // Register Providers...
                })
                .Build()
                .Run();
        }
    }
}
```
The invocation to ```.ConfigureApp<TApplication>()``` initializes a ```WebHostBuilder``` with dependencies registered and configured according to configuration specified in ```appsettings.json```. The generic type parameter ```TApplication```, defines the ```startup.cs``` type implemented above  (```MyApplication```).  

At this point the application is defined, built and running.  
Below is detailed documentation of the 
But what is actually happening under the hood? 


#### ```.ConfigureApp<MyApplication>()```
The method ```ConfgureApp<TApplication>()```, takes care of registering all required dependencies and initialize all provider configurations.  

#### WebHostBuilder
Frist, an instance of ```IConfiguration``` is created, registering settings from ```appsettings.{environment}.json```, from environment variables or from command-line arguments (```params string[] args```). The created instance is associated with the ```WebHostBuilder```. Other hosting, environment and configuration related services are configured.
* Using kestrel, ```.UseKestrel()```
* Setting content root, ```.UseContentRoot(path)```
* Setting environment, ```.UseEnvironment(environment)```
* Registering configuration instance, ```.UseConfiguration(configuration)```
* Registering url's, ```.UseUrls(urls)```
* Configuring shutdown timeout, ```.UseShutdownTimeout(10)```
* Enabling capture startup errors, ```.CaptureStartupErrors(true)```

#### Configure Services
Second, service dependencies for Nano and third-party providers gets added to the ```IServiceCollection```.  
* The ```IApplication``` interface is registered to resolve to the application implementation.
* The ```IConfiguration``` interface is registered as a singleton dependency, and all sections is loaded into to different types of config option instances, that gets registered as dependencies as well.  
* The ```IService``` interface is registered to resolved to the ```DefaultService``` implementation, and like-wise the ```IServiceSpatial``` interface to the ```DefaultServiceSpatial```.  
* The ```BaseDbContext``` is resolves to ```DefaultDbContext``` implementation, optionally overridable by a specific type injection, resulting in both  ```BaseDbContext``` and ```DefaultDbContext``` resolving to that. Optionally, the data context may be configured to use distributed memory cache, if enabled in configuration.  
* The ```IEventing``` is defaulted to resolve using ```NullEventing```, meaning disabling eventing. Optionally overridable by a specific type injection.  

Hosting and application related dependencies
* Api Client, All classes deriving from ```BaseApi``` is registered with scoped life-cycle.
* Api Versioning, 
* Hosting Middleware (Exception, ContentType)
* Mvc (QueryModelBinder, Json Serializer)
* Controllers
* View Components
* Session (switch)
* Swagger / Swashbuckle Documentation (switch)
* Logging Middleware  (switch)
* Trace Identifier Middleware (switch)
* Localizations (switch)
* Build / Migrate Database
* UseStaticFiles
* UseForwardedHeaders
* MVC MapRoute (Default)
* UseExceptionHandler
* UseStatusCodePagesWithRedirects

For a full list of available dependencies, see [Appendix: Injected Dependencies](injected-dependencies)

#### ```.ConfigureServices(...)```

#### Use Application
Finally, Nano injects the service application implementation as the startup class of the ```WebHost```, by:
* Using Startup, ```.UseStartup<TApplication>()``