Providers are what you can call _almost required_ dependencies.  
Even though a provider may be omitted in the application, it's rarely the preferred approach, and not recommended. 

The behavior and configuration of providers is defined in sections in ```appsettings.json``` file. Their dependencies are registered when building the application, and initialized when the applications starts up.  

### Provider Dependency Order
Be aware, that the order that the provider dependencies are registered and initialized matter!  

The logging provider should be registered first, allowing other providers to inject dependency for logging. Next, the data provider and last eventing, as shown in the full provider sample below.

```csharp
using Microsoft.AspNetCore.Hosting;
using Nano.App;
using Nano.App.Extensions;
using Nano.Data.Providers.MySql;
using Nano.Eventing.Providers.EasyNetQ;
using Nano.Logging.Providers.Serilog;
using Org.Data;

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
                    x.AddDataContext<MySqlProvider, MyDbContext>();
                    x.AddEventing<EasyNetQProvider>();
                })
                .Build()
                .Run();
        }
    }
}
```
