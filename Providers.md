Providers are what you can call _almost_ required dependencies.  

#### Table of Contents
* [Summary](providers#summary)
* [Registration](providers#registering)
* [Implementations](providers#implementations)

*** 

### Summary
Providers are what you can call _almost required_ dependencies.  
Even though a provider may be omitted in the application, it's rarely the preferred approach, and not recommended. 

The behavior and configuration of providers is defined in sections in ```appsettings.json``` file. Their dependencies are registered when building the application, and initialized when the applications starts up.  

The different providers are described in the sub-sections of this. This section emphasizes on registration and initialization of providers in general.  

*** 

### Registration
To complete the application entry implementation, the dependencies for the providers must be registered.  

Nano extends the ```IServiceCollection```, with methods for registering the providers. 

##### Sample Implementation
```csharp
.ConfigureServices(x =>
{
    x.AddLogging<TProvider>(); // Logging Provider
    x.AddDataContext<TProvider, TContext>(); // Data Provider
    x.AddEventing<TProvider>(); // Eventing Provider
})
```
_**BE AWARE**: The order of which the dependencies are registered is important. It's recommended to register then provider for logging first, allowing subsequent registrations to access logging. Next, register the data provider, and last the provider for eventing._  

*** 

### Implementations
The supported provider implementations in Nano, can be referenced in the [The Appendix - Supported Providers](supported-providers).

*** 