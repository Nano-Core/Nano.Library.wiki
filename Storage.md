### Table of Contents
* [Summary](#summary)
* [Configuration](#configuration)
* [Storage Provider](#storage-provider)
* [Storage Registration](#storage-registration)
* [Health Checks](#health-checks)
* [Injected Services](#injected-services)

*** 

### Summary
Nano supports cloud storage integration.  

The ```IStorageProvider``` is registered during startup, and the implementing type defines the storage provider used in the application.  

*** 

### Configuration
The ```Storage``` section of the configuration defines storage in the application.  

The section is serialized into an instance of ```StorageOptions```, and injected as dependency during startup, thus available for injection throughout the application.  

See [Appendix - App Settings - Storage](app-settings-storage) for details about the section and the meaning of the variables.  

##### Eventing Section
```json
  "Storage": {
    "AccountName": null,
    "AccountKey": null,
    "ShareName": null,
    "EnableHealthCheck": true,
    "UnhealthyStatus": "Unhealthy"
  },
```
 
***

### StorageProvider
Nano provides several storage providers (and more added on request), so usually there is no need to implement a custom data provider for your application.  

Storage providers implements the interface ```IStorageProvider```. It contains a single method ```Configure(...)```, that is responsible for handling any configuration and setup required for the storage provider.  

The eventing providers currently supported by Nano, can be referenced in the [Appendix - Supported Providers](supported-providers).  

*** 

### Storage Registration
The storage provider must be registered as dependencies.
Invoke the method ```.AddStorage<TProvider>();```, using the storage provider implementation as generic type parameters.

##### Sample Implementation
```csharp
.ConfigureServices(x =>
{
    x.AddStorage<EasyNetQProvider>();
})
```

***

### Health Checks
When enabling health-checks in the storage section of the confiugration, the application will be configured with a health-check for the storage provider. When the application starts, a check is made to ensure that the storage provider is up and running, returning a healthy status code when checked.  

The health status of the application, including the storage provider, can be found here:  
* ```http://{host}:{port}/healthz```  

***

### Injected Services
When building the storage provider, dependencies related to eventing is configured and initialized.  

##### Dependencies:  
* ```Nano.Storage.StorageOptions```
* ```Nano.Storage.Interfaces.IStorageProvider```

For a full list of services and dependencies, see [[Injected Dependencies]]

***
