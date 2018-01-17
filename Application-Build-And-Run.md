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
The method ```ConfigureApp<TApplication>()``` is responsible for defining hosting, environment, application, services, dependencies and so on. It's not recommended to bypass it!  

A ```WebHostBuilder``` is returned, having dependencies registered and services configured, based on the configuration specified in ```appsettings.json```. The generic type parameter ```TApplication```, defines the ```startup.cs``` type implemented above  (```MyApplication```).  

At this point the application is defined, built and running.  

#### ```ConfigureApp<TApplication>()```
##### Configuration
Frist, an instance of ```IConfiguration``` is created, registering the configuration from ```appsettings.{environment}.json```, from environment variables or from command-line arguments (```params string[] args```). The created instance is associated with the ```WebHostBuilder```.  

##### Hosting and Environment 
Other hosting, environment and configuration related services are configured as shown below.
* Using kestrel, ```.UseKestrel()```
* Setting content root, ```.UseContentRoot(path)```
* Setting environment, ```.UseEnvironment(environment)```
* Registering configuration instance, ```.UseConfiguration(configuration)```
* Registering url's, ```.UseUrls(urls)```
* Configuring shutdown timeout, ```.UseShutdownTimeout(10)```
* Enabling capture startup errors, ```.CaptureStartupErrors(true)```

##### Service Dependencies
Application parts belonging to both Nano and to various third-party service providers, gets injected and configured. A full overview of available services and dependencies is available here: [Appendix: Injected Dependencies](injected-dependencies).