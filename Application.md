The application part of Nano, covers initializing the service and hosting the web-process.  

The interface ```IApplication``` defines an application, and is registered as singleton dependency when building the ```WebHost```.  

The abstract class ```BaseApplication``` defines the top-most application functionality, it has an abstract implementation  of ```IApplication``` interface, and contains an important static method ```ConfigureApp<TApplication>()```, that initializes the Nano library's providers and dependencies.  

The ```DefaultApplication``` derives from ```BaseApplication<IConfiguration>```, using the default Microsoft ```IConfiguration``` as generic type. It has concrete implementation of ```IApplication```.  

### Start-Up
The ```BaseApplication.ConfigureApp<TApplication>()``` is responsible for initializing the Nano library.  
The generic type parameter ```TApplication```, defines the ```startup.cs``` type of your application. In Nano that is referred to as an application implementation. Since the location is expected to be in the executing assembly, nether the ```BaseApplication``` nor ```DefaultApplication``` can be used directly.  

It's recommended to derive an application implementation from ```DefaultApplication```, and extend by overridding the usual configure methods for additional registrations and setup during application initialization, as shown below.
```csharp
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

After implementing the application ```MyApplication```, the ```program.cs``` class must be altered to initialize and execute your service, and the Nano features. Replace the contents of the method, with the following:
```csharp
public static void Main()
{
    DefaultApplication
        .ConfigureApp<Application>()
        .Build()
        .Run();
}
```

### Dependencies and Providers
The method ```ConfgureApp<MyApplication>()```, takes care of registering all required dependencies and initialize all provider configurations. But what is actually happening under the hood?  

Frist, an instance of ```IConfiguration``` is created, registering settings from ```appsettings.{environment}.json``` or from defined environment variables. The created instance is associated with the ```WebHostBuilder```. Other hosting, environment and configuration related services are configured.
* Using kestrel, ```UseKestrel()```
* Setting content root, ```UseContentRoot(path)```
* Setting environment, ```UseEnvironment(environment)```
* Registering configuration instance, ```UseConfiguration(configuration)```, ```appsettings.{environment}.json```
* Registering Urls, ```UseUrls(urls)```
* Configuring shutdown timeout, ```UseShutdownTimeout(10)```
* Enabling capture startup errors, ```CaptureStartupErrors(true)```


#### Configure Services
Up until now, the initializing does pretty much, as most web applications would normally do.  
Following, Nano configures and registers dependencies for it's different services. Within the ```DefaultApplication.ConfigureApp<TApplication>()``` method, Nano dependencies and .NET Core extensions are registered, as shown below.
```csharp
ConfigureServices(x => 
{ 
  x.AddApp(configuration); 
  x.AddData(configuration); 
  x.AddConfig(configuration); 
  x.AddLogging(configuration); 
  x.AddEventing(configuration); 
})
```
#### Use Application
Finally, Nano injects the service application implementation as the startup class of the ```WebHost```, by:
* Invoking ```UseApplication<MyApplication>(configuration)```

The method registers the hosting as well.
