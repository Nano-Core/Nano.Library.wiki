The application part, involves defining, building and executing the ```WebHost```.  

The interface ```IApplication``` defines an application, registered as singleton dependency when building the ```WebHost```.  

The class ```BaseApplication``` is a base abstract implementation of ```IApplication```. Most importantly, it contains a static method ```ConfigureApp<TApplication>()```, that initializes all providers and dependencies required. The ```appsettings``` configuration file allows for control the registered services and their behavior. More about that later...  

The ```DefaultApplication``` derives directly from ```BaseApplication<IConfiguration>```, using the default Microsoft ```IConfiguration``` as generic parameter type. It has concrete implementations of all members from ```IApplication``` / ```BaseApplication<TApplication>```.  

### Start-Up
The application implementation is essential the ```startup.cs``` class implementation.  
It's recommended to derive the implementation from ```DefaultApplication```, and optionally override methods as needed for further dependency injections and setup. It's recommended to use the application implementation shown below, and instead invoke ```ConfigureServices(...)``` on the ```WebHostBuilder``` in ```Program.Main()``` for additional registrations.  

The file location of the startup class, must be in the executing assembly, why nether the ```BaseApplication``` nor ```DefaultApplication``` can be used directly, and inherited implementation is required.
```csharp
using Microsoft.Extensions.Configuration;
using Nano.App;

public class MyApplication : DefaultApplication 
{ 
    public MyApplication(IConfiguration configuration)
        : base(configuration)
    {

    }
}
```
That's all. Nothing more required for the application implementation.  

### Build and Run
Next, the entry point of the application, usually the static method ```Main()``` from ```program.cs```, needs to build and run the application.

After implementing the application ```MyApplication```, the ```program.cs``` class must be altered to initialize and execute your service, and the Nano features. 

The ```DefaultApplication.ConfigureApp<TApplication>()``` is responsible for initializing the Nano library and it's dependencies. The generic type parameter ```TApplication```, defines the ```startup.cs``` type implemented above  (```MyApplication```). In Nano that is referred to as an application implementation. Replace the method body of ```Main()```, with the following:
```csharp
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
```
At this point the application is implemented, buildable and runnable.  

### Injecting Providers
To finalize the application entry point implementation, provider dependencies needs to be registered, as shown by comment above. Nano supports three types of providers.
* Data
* Logging
* Eventing

Nano extends the ```IServiceCollection```, with methods for registering each provider type. Notice, that the data provider accepts a second generic parameter - the data context of entity framework core (see [[Data]] for details).  

The snippet below, shows how each different provider type is registered and configured.
```csharp
.ConfigureServices(x =>
{
    x.AddLogging<SerilogProvider>(); // Logging Provider
    x.AddDataContext<MySqlProvider, MyDbContext>(); // Data Provider
    x.AddEventing<EasyNetQProvider>(); // Eventing Provider
})
```
For a full list of supported providers, see [Appendix: Supported Providers](supported-providers).

### Nano Dependencies
The method ```ConfgureApp<TApplication>()```, takes care of registering all required dependencies and initialize all provider configurations. But what is actually happening under the hood?  

#### WebHostBuilder
Frist, an instance of ```IConfiguration``` is created, registering settings from ```appsettings.{environment}.json``` or from defined environment variables. The created instance is associated with the ```WebHostBuilder```. Other hosting, environment and configuration related services are configured.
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
#### Use Application
Finally, Nano injects the service application implementation as the startup class of the ```WebHost```, by:
* Using Startup, ```.UseStartup<TApplication>()``