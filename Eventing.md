Nano supports different ways of publishing and subscribing to events.  

Adding eventing annotations to model implementations, provides a way of synchronizing entities between applications. Additionally, custom event models can be implemented and published and well as consumed.  

#### Table of Contents
* **[Summary](eventing#summary)**
* **[Config](eventing#config)**

*** 

### Summary

*** 

### Config
This ```Eventing``` section defines the behavior of eventing (message queueing) in the application.  

The section of the configuration is loaded into and instance of ```EventingOptions```, and added as singleton dependency in the ```IServiceCollection``` during application initialization.  

The ```Eventing``` section of the ```appsettings.json``` configuration file is shown below.  
Default values listed.  
```json
"Eventing": {
  "Host": null,
  "VHost": null,
  "Port": 5672,
  "AuthenticationCredential": {
    "Username": null,
    "Password": null
  },
  "UseSsl": false,
  "Timeout": 30,
  "Heartbeat": 0
}
```
**```Host```**  
The url or ipaddress of the eventing host.  

**```VHost```**  
The virtual host, if any.  

**```Port```**  
The port number.  

**```AuthenticationCredential```**  
The authentication credentials required when connecting to the host. 
* **```Username```** The namespace.  
* **```Password```**  the log-level override for the namespace.  

**```UseSsl```**  
Whether to use ssl when connecting to the eventing provider.  

**```Timeout```**  
The connection timeout.  

**```Heartbeat```**  
The number of seconds between application sending heartbeat to eventing provider.  
A value of zero means disabled.  

*** 

### Eventing Provider
Next, choose an implementation of ```IEventingProvider```.  
The interface contains a single method ```Configure(...)```, responsible for building the configuration required for the eventing provider implementation.  

Nano currently supports the following provider types:
* ```EasyNetQProvider```
* ```GooglePubSubProvider```

*** 

### Eventing Configuration
Last, the eventing provider must be registered as a dependency.  

The sample below, shows how the ```Main()``` of ```program.cs``` should look, when using ```EasyNetQProvider``` as eventing provider.  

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

*** 

### Eventing Dependencies
When configuring the eventing dependencies, the following interfaces are registered in the ```IServiceCollection```, and may be injected into constructors and other members.
* ```Nano.Eventing.EventingOptions```
* ```Nano.Eventing.Interfaces.IEventing```
* ```Nano.Eventing.Interfaces.IEventingProvider```
* ```Nano.Eventing.Interfaces.IEventingHandler<>```  

For a full list of supported dependencies, see [Appendix: Injected Dependencies](injected-dependencies).

*** 

### Null Eventing
By default, ```IEventing``` resolves to ```NullEventing```, which as the name indicates doesn't publish or subscribe to anything. Registering an eventing provider dependency, will override the ```NullEventing``` with the configured eventing provider implementation.  

*** 
