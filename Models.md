Models or entities 

Each operation requires a model to implementing an interface for allowing to use the method. For ```IEntityCreatable``` is required for a model to be passed to the ```IService.Add(...)```. ```DefaultEntity``` implements all required interfaces, which ```IEntityCreatable```, ```IEntityUpdatable``` and ```IEntityDeletable```. That way it's possible to implement read-only models.  


BaseEntity
BaseEntityIdentity<>
DefaultEntity

