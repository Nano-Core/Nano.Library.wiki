### Table of Contents
* [Summary](#summary)
* [Operations](#operations)
  * [Get](#get-operations) 
  * [Add](#add-operations) 
  * [Add or Update](#add-or-update-operations) 
  * [Update](#update-operations) 
  * [Delete](#delete-operations) 

*** 

### Summary
Services represents data repositories within an application.  

The ```IService``` interface contains methods for getting, querying, adding, updating and deleting models in the application. The ```BaseService<TContext>``` implements the interface, and ensures data is stored and retrieved through the data context defined by the generic class parameter and injected into the constructor when resolved at runtime.  

The ```DefaultService``` derives from ```BaseService<DefaultDbContext>```. and the ```DefaultDbContext``` contains overridden methods for saving changes, featuring eventing by annotation and custom extensions for entity framework.  

The services follow the ```UnitOfWork``` pattern.  

### Operations
The ```BaseService<TContext>``` implementation contains various methods for getting, querying, updating, adding and deleting entities in the data context defined by the generic type parameter ```TContext```. This dependency is registered when configuring the data provider.  

The methods definitions of ```IService```, has different generic type constraints, depending on the operation. For instance ```AddAsync<TEntity>```, is constrained to models implementing ```IEntityCreatable```.  

#### Get Operations
Finds the entity with the provided unique key.  
```IEntity GetAsync<IEntity>(key)```

Finds all entities with a key in the provided keys array.  
```IEnumerable<IEntity> GetManyAsync<IEntity>(keys);```  

Finds all entities satisfying the expression.  
```IEnumerable<IEntity> GetManyAsync<IEntity>(expression);```  

Finds all entities satisfying the criteria, pagination and ordering of the query criteria.  
```IEnumerable<IEntity> GetManyAsync<IEntity, IQueryCriteria>(queryCriteria);```  

Finds all entities satisfying the pagination and ordering of the query.  
```IEnumerable<IEntity> GetAllAsync<IEntity>(query);```  

#### Add Operations
Adds the provided entity.  
```EntityCreatable AddAsync<IEntityCreatable>(entity);```  

Adds the provided array of entities.  
```void AddManyAsync<IEntityCreatable>(entities);```  

#### Update Operations
Updates the provided entity.  
```IEntityUpdatable Update<IEntityUpdatable>(entity);```  

Updates the provided array of entities.  
```void UpdateManyAsync<IEntityUpdatable>(entities);```  

Updates the entities satisfying the provided criteria, and updates all entities with the property values of the provided update entity.  
```void UpdateManyAsync<IEntityUpdatable>(criteria, update);```  

Updates the entities satisfying the provided selectExpr, and updates all entities with the property values of the provided updateExpr.  
```void UpdateManyAsync<IEntityUpdatable>(selectExpr, updateExpr);```  

#### Add or Update Operations
Adds or updates the provided entity.  
```IEntityCreatableOrUpdatable AddOrUpdateAsync<IEntityCreatableAndUpdatable>(entity);```  

Adds or updates the provided array of entities.  
```void AddOrUpdateManyAsync<IEntityCreatableAndUpdatable>(entities);```  

#### Delete Operations
Deletes the provided entity.  
```IEntityDeletableDeleteAsync<IEntityDeletable>(entity);```  

Deletes the provided array of entities.  
```void DeleteManyAsync<IEntityDeletable>(entities);```  

Deletes all the entities satisfying the provided criteria.  
```void DeleteManyAsync<IEntityDeletable>(criteria);```  

Deletes all the entities satisfying the provided expression.  
```void DeleteManyAsync<IEntityDeletable>(expression);```  
