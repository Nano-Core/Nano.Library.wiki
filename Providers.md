Providers are what you can call _almost required_ dependencies.  
Even though a provider may be omitted in the application, it's rarely the preferred approach, and not recommended. 

The behavior and configuration of providers is defined in sections in ```appsettings.json``` file. Their dependencies are registered when building the application, and initialized when the applications starts up.  

### Provider Registration Order
Be aware, that the order that the provider dependencies are registered and initialized matter!  

The logging provider should be registered first, allowing other providers to inject dependency for logging. Next, the data provider and last eventing.

Provider Order
* Logging Provider
* Data Provider / Data Context
* Eventing Provider


