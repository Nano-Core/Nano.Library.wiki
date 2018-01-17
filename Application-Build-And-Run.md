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