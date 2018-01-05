The application part of Nano, covers initializing the service and hosting the web-process.  

The interface ```IApplication``` defines an application, and is registered as singleton dependency when building and running the application.  

The abstract class ```BaseApplication<TConfig>``` defines the top-most application functionality, has an abstract implementation of ```IApplication```, and serves to allow custom ```IConfiguration``` implementation through the generic constraint.  

The ```DefaultApplication``` derives from ```BaseApplication<IConfiguration>```, using the default .NET Core ```IConfiguration``` implementation. It has concrete implementation of ```IApplication```, and contains a static method called ```ConfigureApp```, that initializes the Nano framework providers and dependencies.  

### Start-Up
As mentioned, the ```DefaultApplication``` is responsible for initializing the Nano library and it's features into your application. The implementation is similar to the standard ```startup.cs```, and that class is expected by .NET to be located in the start-up project, why the ```DefaultApplication``` can't be used directly to run your service, as it's located within Nano.  
Instead, a derived application / start-up class must be implemented. as shown below.
```csharp
public class MyApplication : DefaultApplication 
{ 

}
```
Nothing more is needed.  
Simply, your application implementation needs to be located in your assembly.  

### Build and Run
After implementing your application, the ```program.cs``` class must be altered to initialize and execute your service, and the Nano features. Add the following to the static ```Main()``` method.
```csharp
DefaultApplication
    .ConfgureApp<MyApplication>()
    .Build()
    .Run();
```
The ```ConfgureApp<MyApplication>()``` method takes care of all the initialization, explained next.  

Be aware, that deriving your application from ```BaseApplication<TConfig>``` instead of ```DefaultApplication```, bypasses all Nano Features and is NOT recommended, unless custom configuration provider is required.  

### Under the hood
When using the ```DefaultApplication``` as shown above, Nano silently initializes dependencies and features, commonly needed by service applications. But what is actually happening under the hood?  

#### Web Host Builder
To begin with, the ```IConfiguration``` instance is created, loading the ```appsettings.json``` and defined environmental variables, registered as singleton dependency. Next, a series of rudimentary .NET Core registrations are added to the ```WebHostBuilder```. These involves:
* Using Kestrel, ```UseKestrel()```
* Setting content root, ```UseContentRoot(path)```
* Setting environment, ```UseEnvironment(environment)```
* Configuring shutdown timeout, ```UseShutdownTimeout(10)```
* Enable capturing startup errors, ```CaptureStartupErrors(true)```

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
