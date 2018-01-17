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


At this point the application is implemented, buildable and runnable.  