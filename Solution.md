The solution structure is rather simple, when using Nano.  

Having a separate project for models, criteria and events, can be beneficial when other services needs to interact or exchange messages. It's completely viable to choose a different structure, as Nano isn't dependent on any specific structure.  

### Solution Structure
It's recommended to follow the solution structure as shown below.  
#### Models (shared)
* Criterias
  * ```MyeQueryCriteria.cs```
* Events
  * ```MyCreatedEvent.cs```
* ```MyEntity.cs```

#### Service (entry-point)
* Controllers
  * ```MyController.cs```
* Data
  * Mappings
    * ```MyEntityMapping.cs```
  * Migrations
    * ```Initial.cs```
  * ```MyDbContext.cs```
* Eventing
  * ```MyCreatedHandler.cs```
* Views
* ```appsettings.{environment}.json```
* ```Program.cs```
* ```MyApplication.cs```
