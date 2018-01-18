Entity Change tracking events: 
Add Publish attribute to class / method and a standard Foreign Key event will be published with { Id, Type, } 
Add Subscribe attribute to class / method to automatically subscribe to these published event.  
The events are published as Direct, so only one service reacts. Same method is executed in the service and a foreign key record is stored in the remote service. 

Custom Event publish / subscribe: 

Publish: Overload Controller methods, or add new methods to default controllers and use the IEventingProvider through dependency injection and publish the custom event. 

Subscribe: Register IEventHandler<TEvent> implementations when configuring services in the Application. Implement the required Callback method, to handle consumption of the message received. 


NOTE: The IEVentingProvider registration must be done after the data context registration, otherwise support for annotated eventing will be omitted. Basically  

IEventHandler implementations should not be placed in any shared assembly used by other nano-services, as they will get registered during application startup. 






### Event Handlers





### Eventing Provider
Next, choose an implementation of ```IEventingProvider```.  
The interface contains a single method ```Configure(...)```, responsible for building the configuration required for the logging provider implementation.  

Nano currently supports the following provider types:
* ```EasyNetQProvider```
* ```GooglePubSubProvider```

### Eventing Configuration
Last, the eventing provider must be registered as a dependency.  

The sample below, shows how the ```Main()``` of ```program.cs``` should look, when using ```EasyNetQProvider``` as logging provider.  

**WARNING**: The order of which provider dependencies gets configured, influences service availability during application initialization. It's recommended to follow the guide-lines described in [Provider Registration Order](Providers#provider-registration-order).  
```csharp
using Microsoft.AspNetCore.Hosting;
using Nano.App;
using Nano.App.Extensions;
using Nano.Eventing.Providers.EasyNetQ;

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
                    x.AddEventing<EasyNetQProvider>();
                })
                .Build()
                .Run();
        }
    }
}
```

### Eventing Dependencies
When configuring the data dependencies, the following interfaces are registered in the ```IServiceCollection```, and may be injected into constructors and other members.
* ```Nano.Eventing.EventingOptions```
* ```Nano.Eventing.Interfaces.IEventing```
* ```Nano.Eventing.Interfaces.IEventingProvider```
* ```Nano.Eventing.Interfaces.IEventingHandler<>```

For a full list of supported dependencies, see [Appendix: Injected Dependencies](injected-dependencies).