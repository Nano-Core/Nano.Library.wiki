Services represents data repositories within an application.  

#### Table of Contents
* [Summary](#summary)
* [Operations](#operations)

*** 

### Summary
The ```IService``` interface contains methods for getting, querying, adding, updating and deleting models in the application. The ```BaseService<TContext>``` implements the interface, and ensures data is stored and retrieved through the data context defined by the generic class parameter and injected into the constructor when resolved at runtime.  

The ```DefaultService``` derives from ```BaseService<DefaultDbContext>```. and the ```DefaultDbContext``` contains overridden methods for saving changes, featuring eventing by annotation and custom extensions for entity framework.  

The services acts as repositories and follow the ```UnitOfWork``` pattern.  

### Operations
The ```BaseService<TContext>``` implementation contains various methods for getting, querying, updating, adding and deleting entities in the data context defined by the generic type parameter ```TContext```. This dependency is registered when configuring the data provider.  

The method samples shown below, are defined using the lowest denominating generic type constraint. See [[Models]] for further details.  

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

Updates the entities satisfying the provided criteria, and updates all entities with the property values of the provided update entity.  
```void UpdateMany<IEntityUpdatable>(criteria, update);```  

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

Deletes all the entities satisfying the provided criteria.  
```void DeleteMany<IEntityDeletable>(criteria);```  

Deletes all the entities satisfying the provided expression.  
```void DeleteMany<IEntityDeletable>(expression);```  
