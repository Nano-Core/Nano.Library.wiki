### Table of Contents
* [Summary](#summary)
* [Object Model](#object-model)
* [Data Mappings](#data-mappings)
* [Triggers](#triggers)
* [Query Criteria](#query-criteria)
* [Import Annotations](#import-annotations)
* [Include Annotations](#include-annotations)
* [Eventing Annotations](#eventing-annotations)
* [Validation Annotations](#validation-annotations)
* [Audit](#audit)
* [Soft Delete](#soft-delete)

*** 

### Summary
Models, also referred to as entities, represent the definitions of data in the application.   

Derive a model implementation from ```DefaultEntity```, and inherit the default probabilities of Nano models. Alternatively, derive models directly from the underlying interfaces and abstractions implemented by ```DefaultEntity```, for greater flexibility and control over the model implementations. 

Through the data mapping implementations, models are associated with a data context. Model represents tables and their properties columns, in the database.  

Models may be annotated with attributes for validation, data import and/or eventing.  

***

### Object Model
The object model, from which custom models can be derived, consists of a few abstractions and a set of interfaces.  

The top-most interface definition for a model, is ```IEntity```. Many parts of Nano requires a model to be of that type, so it should always be implemented by any model.  

Most of the other interfaces defines the kind of operation is supported by the model. The repository pattern implemented by ```IService```, expects models to implements the interfaces associated with the create, read, update and delete (CRUD) operations. See [Services Operations](services#operations) for further details on operations used with models.  

The interface ```IEntityIdentity<TIdentity>```, defines an entity with an identifier property - ```Id```. The ```TIdentity``` generic type parameter can be any desired type, though it's recommended to use ```System.Guid```. Note, that it's possible to specify the identifier when creating entities through controller create action.

##### Object Model Interfaces Diagram
![adsda](https://raw.githubusercontent.com/wiki/Nano-Core/Nano.Library/Images/Models-Interfaces.png)

The ```BaseEntity``` implements all interfaces, except ```IEntityIdentity<TIdentity>```. The ```DefaultEntity``` derives from ```BaseEntity``` and additionally implements the interface ```IEntityIdentity<Guid>```. Basically, deriving from the default implementation, enriches your models with a property for the unique identity and for the date it was created.  

##### Object Model Base Classes Diagram
![adsda](https://raw.githubusercontent.com/wiki/Nano-Core/Nano.Library/Images/Models-Classes.png)

*** 

### Data Mappings
Nano uses Entity Framework for mapping models to database tables.  

The [Data Context](Data#data-context) defines the class for managing the database session, and as explained associates models with their mappings, through the ```.OnModelCreating(...)``` method. The mapping implementations themselves, should derive from either ```BaseEntityMapping<TEntity>``` or ```DefaultEntityMapping<TEntity>```, depending from which base class the mode is deriving.  

The base mappings implementations, maps the properties of which they are responsible, and additionally set a query filter for ```IsDeleted=0```. 

##### Sample Implementation
Table mapping.
```csharp
public class MyEntityMapping : DefaultEntityMapping<MyEntity>
{
    public override void Map(EntityTypeBuilder<MyEntity> builder)
    {
        base.Map(builder);

        // Entity Framework mapping.
    }
}
```
View mapping.  
Notice, that there is no default mapping class to derived the implementation from, as there is no common mappings when mapping read-only views.  
```csharp
public class MyEntityMapping : BaseEntityQueryMapping<MyEntity>
{
    public override void Map(EntityTypeBuilder<MyEntity> builder)
    {
        // Entity Framework mapping.
    }
}
```


***

### Triggers
Nano supports mapping triggers for the models. 
Note, these triggers are executed on code-level, as part of saving changes to the context of Entity Framework, and not to be confused with database triggers. The implementation is based on the [EntityFramework.Triggers](https://github.com/NickStrupat/EntityFramework.Triggers) library, recommended by Microsoft.  

The triggers are defined as part of the mapping implementation, and may be associated with either insert, update and delete. Furthermore, the action can be invoked either before or after the triggering action.  

##### Sample Implementation
```csharp
using System;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using Nano.Models;
using Nano.Models.Interfaces;

public class MyEntityMapping : DefaultEntityMapping<MyEntity>
{
    public override void Map(EntityTypeBuilder<MyEntity> builder)
    {
        base.Map(builder);
        
        builder
            .OnUpdated(entry =>
            {
                var dbContext = entry.Context;
                var entity = entry.Entity;

                // action implementation.
            });
    }
}
```

Nano supports the following triggers.  
* On Inserted
* On Inserting
* On Updated
* On Updating
* On Deleted
* On Deleting

For more details about triggers and how to use them, consult the docucmenation of [EntityFramework.Triggers](https://github.com/NickStrupat/EntityFramework.Triggers).  

***
### Query Criteria
Nano uses the [DynamicExpression](https://github.com/vivet/DynamicExpression) library to map properties of the query and criteria to a Linq Expression of the entity.  

Query criteria defines a contract for a model. It's used when invoking the ```Query(...)``` method of the controller of the model. Adding properties to the contract and overridding the method ```GetExpression<TEntity>()```, mapping the contract properties to the actual entity, will at runtime dynamically build the ```Expression<T>``` used in Linq queries by Entity Framework (or for that matter any Linq provider).  

Obviously, since query criteria is only used by controller actions, there is no need for them when building console applications.  

#### Query
The base query class contains pagination (number, count) and ordering (by, direction) properties. Naturally, these are used by controller actions and data queries to control the number of returned results as well as the order of which they are sorted.  

#### Criteria
Nano contains a ```DefaultQueryCritiera``` class, implementing the ```IQueryCriteria``` interface, of the  [DynamicExpression](https://github.com/vivet/DynamicExpression) library. It combines a ```Expression<TEntity>``` for the auditable properties ```IsActive```, ```CreateAt``` and ```UpdatedAt```, and expexts a ```DefaultEntity```. If models doesn't derive from ```DefaultEntity```, either derive the query criteria from ```BaseQueryCriteria``` or implement the interface ```IQueryCriteria``` directly.  

So simply, create a class deriving from ```DefaultQueryCritiera```, add criteria properties, and last override the ```GetExpression<TEntity>()``` method mapping the criteria properties to the entity properties, as shown below.  

```csharp 
using DynamicExpression;
using Nano.Models.Criterias;

  namespace Org.Service.Models.Criterias
  {
    public class MyQueryCriteria : DefaultQueryCriteria
    {
        public virtual string PropertyOne { get; set; }

        public override CriteriaExpression GetExpression<TEntity>()
        {
            var filter = base.GetExpression<TEntity>();

            if (this.PropertyOne != null)
                filter.StartsWith("PropertyOne", this.PropertyOne);

            return filter;
        }
    }
}
```

*** 

### Import Annotations
Annotating a model with the ```DataImportAttribute(...)```, will instruct Nano to import data from the source downloaded from the url passed to it`s constructor, during application startup. Note, that this only happens when the database is created the first time.  

Ensure, that the source can be serialized into a list of the type annotated by the attribute.  

The features is mostly used when operating with in-memory databases, and data should be seeded every time the application starts up.  

##### Sample Implementation
```csharp
using Nano.Data.Attributes;
using Nano.Models;

[DataImport("myurl")]
public class MyEntity : DefaultEntity
{

}
```

*** 

### Include Annotations
Annotating a property with the ```IncludeAttribte```, instructs the repository layer to fetch additional data when querying the entity. It works similar to the ```IQueryable.Include(...)``` extension, but allows for design-time definition. The property must be a class and have a navigation relations, otherwise the annotation is ignored.   

The maximum query (join) depth for a model having properties decorated with ```IncludeAttribte```, can be set in the data options of the configuration, ```QueryIncludeDepth```.  

***

### Eventing Annotations
When building micro-service applications, managing relations and dependencies of shared models, becomes a challenge. The eventing attributes provides a very simple method publishing change notifications in one application, and subscribing to it in another.  

Eventing attributes is similar to database foregin-key relations, just in between services. The ```PublishAttribute``` publishes an ```EntityEvent``` whenever an instance is either created or deleted. When receiving an event subscribed to by a model annotated with the ```SubscribeAttribute```, the built-in ```EntityEventHandler``` handles the event, and likewise creates or deletes the instance.  

The contract between the publisher and the subscriber is the type ```EntityEvent```, using the entity type name (```Type.Name```, and not ```Type.FullName```), when routing the event. The subscriber doesn't have any knowledge about the event being fired, and shouldn't. By convention, the relationship is loosely coupled.  

##### Sample Implementation
```csharp
using Nano.Eventing.Attributes;
using Nano.Models;

[Publish]
[Subscribe]
public class MyEntity : DefaultEntity
{
    [PhoneNumber]
    public virtual string PhoneNumber { get; set; }
}
```

**NOTE**: Avoid sharing models having ```SubscribeAttribute```, with other Nano services, as the eventing subscription will be initialized unintentionally for that service as well.  

- EVENTING: BE AWARE that it is NOT like this description::: To ensure models shared between serviecs, doesn't accidently setup eventing subscriptions for models included from external 
            sources that contains the SubscribeAttribute, only consumers for entity events are set up for models in namespaces that is starting with the same
            as the executing assembly. Same goes for IEventHandler implementations.


***

### Validation Annotations
The standard model state validation from .Net Core applies.  See [Model Validation](controllers#model-validation) for further details.  

Nano implements a attribute for validating a phone number, the ```PhoneNumberAttribute```.  

##### Sample Implementation
```csharp
using Nano.Models;
using Nano.Models.Attributes;

public class MyEntity : DefaultEntity
{
    [PhoneNumber]
    public virtual string PhoneNumber { get; set; }
}
```

***

### Audit
When audit is enabled in the data section of the configuration, changes to all entities deriving from ```IEntity``` will be tracked. Auditting happens automatically and is executed asynchronously, to avoid impacting the response time.  

Two additional tables are created in the database for audit data storage. 
* ```__EFAudit```
* ```__EFAuditProperties```  
The tables are created even when ```UseAudit``` is disabled, but they will remain empty. This is in order to be able to switch at a later time, without having to worry about database migrations. The frist, contains a row for each change made to an entity, while the second stores one row for each property of the entity.  

To include a model for audit, just implement the empty interface ```IEntityAuditable```. Though normally this isn't required explicitly as all models is included when deriving from ```DefaultEntity``` and auditing is enabled for the application.  
To exclude models implement the ```IEntityAuditableNegated``` or ```ExcludeAttribute```

The audit implementation is based on the [EntityFramework Plus](https://github.com/zzzprojects/EntityFramework-Plus) project.

***

### Soft Delete
In order for soft deletion to be enabled, it much be enabled in the data section of the configuration.  

When implementing the interface ```IEntityDeletableSoft```, or when deriving a model implementation from the ```DefaultEntity```, the entity will be soft deleted when removed from the data context. When soft deleted, the data doesn't get removed, but the row gets flagged as deleted, and filtered out in future queries.  

##### Unique Indexes
When dealing with soft deleted entities, together with unique indexes, a conflict can arise having one or more deleted entities with duplicate unique values. Nano automatically adjusts unique indexes, appending the ```IsDeleted``` property. This is with the exception of the property defined as primary key.

##### Cascade Delete
Opposite of using regular delete, soft-deleting entities doesn't support cascading deletes.

***
