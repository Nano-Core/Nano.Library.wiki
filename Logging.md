All logging is handled by ```Serilog```.  
It's behavior is controlled solely through configuration in ```appsettings```.  

Logging is automatically configured and initialized during application startup, and the necessary logging interfaces gets registered in the service collection.  




### Logging Provider
Next, choose an implementation of ```ILoggingProvider```.  
The interface contains a single method ```Configure(...)```, responsible for building the configuration required for the logging provider implementation.  

Nano currently supports the following provider types:
* ```SerilogProvider```

### Logging Configuration
Last, the logging provider must be registered as a dependency.  
The sample below, shows how the ```Main()``` of ```program.cs``` should look, when using ```SerilogProvider``` as logging provider.  
 
```csharp
using Microsoft.AspNetCore.Hosting;
using Nano.App;
using Nano.App.Extensions;
using Nano.Logging.Providers.Serilog;

namespace Org
{
    public class Program
    {
        public static void Main()
        {
            BaseApplication
                .ConfigureApp<MyApplication>()
                .ConfigureServices(x =>
                {
                    x.AddLogging<SerilogProvider>();
                })
                .Build()
                .Run();
        }
    }
}
```

### Logging Dependencies
When configuring the data dependencies, the following interfaces are registered in the ```IServiceCollection```, and may be injected into constructors and other members.
* ```Nano.Logging.LoggingOptions```
* ```Microsoft.Extensions.Logging.ILogger```
* ```Microsoft.Extensions.Logging.ILogger<>```
* ```Microsoft.Extensions.Logging.ILoggerFactory```
* ```Nano.Logging.Interfaces.ILoggingProvider```

For a full list of supported dependencies, see [Appendix: Injected Dependencies](injected-dependencies) 