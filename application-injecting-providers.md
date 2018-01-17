### Injecting Providers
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