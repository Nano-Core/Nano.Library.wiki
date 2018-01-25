It's recommended to follow the solution / project structure as shown below. The structure is rather simple.  
Having a separate project for models, criteria and events, can be beneficial when other services needs to interact or exchange messages. It's completely viable to choose a different structure, as Nano isn't dependent on any specific structure.  

Org.Service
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
* ```appsettings.{environment}.json```
* ```Program.cs```
* ```MyApplication.cs```

Org.Service.Models
* Criterias
  * ```MyeQueryCriteria.cs```
* Events
  * ```MyCreatedEvent.cs```
* ```MyEntity.cs```