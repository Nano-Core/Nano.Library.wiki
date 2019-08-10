### Table of Contents
* [Summary](#summary)
* [Configuration](#configuration)
* [Worker Process](#worker-pricess) 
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
The ```Console``` section of the configuration defines behavior related to the application. The section is deserialized into an instance of ```ConsoleOptions```, and injected as dependency during startup, thus available for injection throughout the application.  

See [Appendix - App Settings](app-settings) for details about the console section and the meaning of the variables.

##### Console Section
```json
"Console": 
{

}
```
*** 

### Worker Process


*** 

### Injected Services
When building the ```ConsoleHost```, dependencies related to hosting is configured and initialized. This evolves around defining the process and environment in which the application is executing in.  

##### Dependencies:  
* ```Nano.Console.ConsoleOptions```  

For a full list of services and dependencies, see [[Injected Dependencies]]

***