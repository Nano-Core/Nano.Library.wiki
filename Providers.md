Providers are what you can call _almost required_ dependencies.  

#### Table of Contents
* **[Summary](providers#summary)**
* **[Provider Order](providers#provider-order)**
* **[Registering Providers](providers#registering-providers)**

*** 

### Summary
Providers are what you can call _almost required_ dependencies.  
Even though a provider may be omitted in the application, it's rarely the preferred approach, and not recommended. 

The behavior and configuration of providers is defined in sections in ```appsettings.json``` file. Their dependencies are registered when building the application, and initialized when the applications starts up.  

*** 

### Provider Order!
Be aware, that the order that the provider dependencies are registered and initialized matter!  

The logging provider should be registered first, allowing other providers to inject dependency for logging. Next, the data provider and last eventing, as shown in the full provider sample below.


**WARNING**: The order of which provider dependencies gets configured, influences service availability during application initialization. It's recommended to follow the guide-lines described in [Provider Registration Order](Providers#provider-registration-order).  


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

*** 

### Registering Providers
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

***