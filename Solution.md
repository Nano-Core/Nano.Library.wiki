The recommended structure for the solution is shown below.  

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