The ```BaseService<TContext>``` implementation contains the following methods:

Each operation requires a model to implementing an interface for allowing to use the method. For ```IEntityCreatable``` is required for a model to be passed to the ```IService.Add(...)```. ```DefaultEntity``` implements all required interfaces, which ```IEntityCreatable```, ```IEntityUpdatable``` and ```IEntityDeletable```. That way it's possible to implement read-only models.  

The generic parameters below is shown with the lowest delimeter required by the methods generic type constraints.

### Get  
Finds the entity with the provided unique key.  
```IEntity Get<IEntity>(key);```  

Finds all entities satisfying the pagination and ordering of the query.  
```IEnumerable<IEntity> GetAll<IEntity>(query);```  

Finds all entities with a key in the provided keys array.  
Method: ```IEnumerable<IEntity> GetMany<IEntity>(keys);```  

Finds all entities satisfying the expression.  
```IEnumerable<IEntity> GetMany<IEntity>(expression);```  

Finds all entities satisfying the criteria, pagination and ordering of the queryCriteria.  
```IEnumerable<IEntity> GetMany<IEntity, IQueryCriteria>(queryCriteria);```  

### Add  
Adds the provided entity.  
```EntityCreatable Add<IEntityCreatable>(entity);```  

Adds the provided array of entities.  
```void AddMany<IEntityCreatable>(entities);```  

### Update
Updates the provided entity.  
```IEntityUpdatable Update<IEntityUpdatable>(entity);```  

Updates the provided array of entities.  
```void UpdateMany<IEntityUpdatable>(entities);```  

Updates the entities satisfying the provided selectExpr, and updates all entities with the property values of the provided updateExpr.  
```void UpdateMany<IEntityUpdatable>(selectExpr, updateExpr);```  

### Add or Update
Adds or updates the provided entity.  
```IEntityCreatableOrUpdatable AddOrUpdate<IEntityCreatableAndUpdatable>(entity);```  

Adds or updates the provided array of entities.  
```void AddOrUpdateMany<IEntityCreatableAndUpdatable>(entities);```  

### Delete
Deletes the provided entity.  
```IEntityDeletableDelete<IEntityDeletable>(entity);```  

Deletes the provided array of entities.  
```void DeleteMany<IEntityDeletable>(entities);```  

Deletes all the entities satisfying the provided expression.  
```void DeleteMany<IEntityDeletable>(expression);```  