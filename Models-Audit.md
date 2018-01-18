#### Audit / Transaction Log
By enabling ```UseAudit``` in appsettings data section, audit tracking is enabled for all entities deriving from ```IEntity```. Two tables are created storing audits (even when ```UseAudit``` is disabled, but will remain empty).
* ```__EFAudit```
* ```__EFAuditProperties```

The frist, contains a row for each change made to an entity, while the second stores one row for each property of the entity.  

The audit implementation is based on the [EntityFramework Plus](https://github.com/zzzprojects/EntityFramework-Plus).
* Annotations, Include / Exclude
* Includes all ```IEntity``` types and all properties by default

Auditting is by default enabled for all Nano entities, but are saved asynchronously as background tasks when data context saves changes, and as a result doesn't impact the responsiveness of the application, but could increases server ressource usage slightly.
