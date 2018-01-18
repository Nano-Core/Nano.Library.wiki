Services act as repositories within an application.  

The ```IService``` interface contains methods for getting, querying, adding, updating and deleting models in the application. The ```BaseService<TContext>``` implements the interface, and ensures data is stored and retrieved through the data context defined by the generic class parameter and injected into the constructor when resolved at runtime.  

The ```DefaultService``` derives from ```BaseService<DefaultDbContext>```. and the ```DefaultDbContext``` contains overridden methods for saving changes, featuring eventing by annotation and custom extensions for entity framework.  

The services acts as repositories and follow the ```UnitOfWork``` pattern.  

### Service Dependencies
The  

### Service Operations
The ```BaseService<TContext>``` implementation contains the following methods:

Each operation requires a model to implementing an interface for allowing to use the method. For ```IEntityCreatable``` is required for a model to be passed to the ```IService.Add(...)```. ```DefaultEntity``` implements all required interfaces, which ```IEntityCreatable```, ```IEntityUpdatable``` and ```IEntityDeletable```. That way it's possible to implement read-only models.  

The generic parameters below is shown with the lowest delimeter required by the methods generic type constraints.

**Get**  
Finds the entity with the provided unique key.  
Method: ```IEntity Get<IEntity>(key);```  

**Get All**  
Finds all entities satisfying the pagination and ordering of the query.  
Method: ```IEnumerable<IEntity> GetAll<IEntity>(query);```  

**Get Many**  
Finds all entities with a key in the provided keys array.  
Method: ```IEnumerable<IEntity> GetMany<IEntity>(keys);```  

Finds all entities satisfying the expression.  
Method: ```IEnumerable<IEntity> GetMany<IEntity>(expression);```  

Finds all entities satisfying the criteria, pagination and ordering of the queryCriteria.  
Method: ```IEnumerable<IEntity> GetMany<IEntity, IQueryCriteria>(queryCriteria);```  

**Add**  
Adds the provided entity.  
Method: ```EntityCreatable Add<IEntityCreatable>(entity);```  

**Add Many**  
Adds the provided array of entities.  
Method: ```void AddMany<IEntityCreatable>(entities);```  

**Update**  
Updates the provided entity.  
Method: ```IEntityUpdatable Update<IEntityUpdatable>(entity);```  

**Update Many**  
Updates the provided array of entities.  
Method: ```void UpdateMany<IEntityUpdatable>(entities);```  

Updates the entities satisfying the provided selectExpr, and updates all entities with the property values of the provided updateExpr.  
Method: ```void UpdateMany<IEntityUpdatable>(selectExpr, updateExpr);```  

**Add or Update**  
Adds or updates the provided entity.  
Method: ```IEntityCreatableOrUpdatable AddOrUpdate<IEntityCreatableAndUpdatable>(entity);```  


**Add or Update Many**  
Adds or updates the provided array of entities.  
Method: ```void AddOrUpdateMany<IEntityCreatableAndUpdatable>(entities);```  

**Delete**  
Deletes the provided entity.  
Method: ```IEntityDeletableDelete<IEntityDeletable>(entity);```  

**Delete Many**  
Deletes the provided array of entities.  
Method: ```void DeleteMany<IEntityDeletable>(entities);```  

Deletes all the entities satisfying the provided expression.  
Method: ```void DeleteMany<IEntityDeletable>(expression);```  