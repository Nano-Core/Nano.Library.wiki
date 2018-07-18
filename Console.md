### Table of Contents
* [Summary](#summary)
* [Configuration](#configuration)
* [Console Host](#console-host-builder)
* [Injected Services](#injected-services)

*** 

### Summary
The ```ConsoleApplication``` derives from ```DefaultApplication```. It initializes the required services and into a service collection, and is able to handle and resolve dependencies, similar to a web application. This is explained in details further down.    

Use the ```ConsoleApplication``` when you require to construct a background-worker, cloud function or similar single executing application.  

##### Sample implementation
```csharp
public class Program
{
    public static void Main()
    {
        ConsoleApplication
            .ConfigureApp()
            .ConfigureServices(x =>
            {
                // Additional dependencies...
            })
            .Build()
            .Run();
    }
}
```

*** 

### Configuration
The ```Console``` section of the configuration defines behavior related to hosting, environment and application. The section is deserialized into an instance of ```ConsoleOptions```, and injected as dependency during startup, thus available for injection throughout the application.  

See [Appendix - App Settings](app-settings) for details about the console section and the meaning of the variables.

##### App Section
```json
"Console": {
}
```

*** 

### Console Host
The ```ConsoleHost``` is a mirrored implementation of ```WebHost```, and is responsible for managing registered dependencies and initializes required services during application startup. Similar to the ```WebHostBuilder``` implementation, Nano has a ```ConsoleHostBuilder```, that is used to build the ```ConsoleHost```.  

The ```ConsoleHostBuilder``` may be used in the same fluent way, as the ```WebHostBuilder```.  

*** 

### Injected Services
When building the ```ConsoleHost```, dependencies related to hosting is configured and initialized. This evolves around defining the process and environment in which the application is executing in.  

For a full list of services and dependencies, see [[Injected Dependencies]]

***