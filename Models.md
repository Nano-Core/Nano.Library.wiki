### Table of Contents
* [Summary](#summary)
* [Object Model](#object-model)
* [Data Mappings](#data-mappings)
* [Import Annotations](#import-annotations)
* [Eventing Annotations](#eventing-annotations)
* [Validation Annotations](#validation-annotations)
* [Audit / Transaction Log](#audit--transaction-log)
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

The interface ```IEntityIdentity<TIdentity>```, defines an entity with an identifier property. The ```TIdentity``` generic type parameter can be any desired type, though it's recommended to use ```System.Guid```.  

##### Object Model Interfaces Diagram
![adsda](https://raw.githubusercontent.com/wiki/Nano-Core/Nano.Library/Images/Models-Interfaces.png)

The ```BaseEntity``` implements all interfaces, except ```IEntityIdentity<TIdentity>```. The property ```IsActive``` is used with soft deletion. If soft deletion is disabled, values will always remain true, and the property can be ignored.  

The ```DefaultEntity``` derives from ```BaseEntity``` and additionally implements the interface ```IEntityIdentity<Guid>```. Basically, deriving from the default implementation, enriches your models with a property for the unique identity and for the date it was created.  

##### Object Model Base Classes Diagram
![adsda](https://raw.githubusercontent.com/wiki/Nano-Core/Nano.Library/Images/Models-Classes.png)

*** 

### Data Mappings
Nano uses Entity Framework for mapping models to database tables.  

The [Data Context](Data#data-context) defines the class for managing the database session, and as explained associates models with their mappings, through the ```.OnModelCreating(...)``` method. The mapping implementations themselves, should derive from either ```BaseEntityMapping<TEntity>``` or ```DefaultEntityMapping<TEntity>```, depending from which base class the mode is deriving.  

The base mappings implementations, maps the properties of which they are responsible, and additionally set a query filter for ```IsActive=True```. 

##### Sample Implementation
```csharp
using System;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using Nano.Models;
using Nano.Models.Interfaces;

public class MyEntityMapping : DefaultEntityMapping<MyEntity>
    where TEntity : DefaultEntity, IEntityIdentity<Guid>
{
    public override void Map(EntityTypeBuilder<MyEntity> builder)
    {
        base.Map(builder);

        // EF Mapping code.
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

[Import("myurl")]
public class MyEntity : DefaultEntity
{

}
```

***

### Eventing Annotations
When building micro-service applications, managing relations and dependencies of shared models, becomes a challenge. The eventing attributes provides a very simple method publishing change notifications in one application, and subscribing to it in another.  

Eventing attributes is similar to database foregin-key relations, just in between services. The ```PublishAttribute``` publishes an ```EntityEvent``` whenever an instance is either created or deleted. When receiving an event subscribed to by a model annotated with the ```SubscribeAttribute```, the built-in ```EntityEventHandler``` handles the event, and likewise creates or deletes the instance.  

The name of the model in the involved applications must be identical, and they will share the same primary key.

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

***

### Validation Annotations
The standard model state validation from .Net Core applies.  See [Model State Validation](controllers#model-state-validation) for further details.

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

### Audit / Transaction Log


When enabling ```UseAudit```, all entities deriving from ```IEntity``` will be included in the audit trail.  

Auditting is by default enabled for all Nano entities, but are saved asynchronously as background tasks when data context saves changes, and as a result doesn't impact the responsiveness of the application, but could increases server ressource usage slightly.




Two additional tables are created in the database for audit data storage. 
* ```__EFAudit```
* ```__EFAuditProperties```  
The tables are created even when ```UseAudit``` is disabled, but they will remain empty. This is in order to be able to switch at a later time, without having to worry about database migrations. The frist, contains a row for each change made to an entity, while the second stores one row for each property of the entity.  

The audit implementation is based on the [EntityFramework Plus](https://github.com/zzzprojects/EntityFramework-Plus) project.

##### Audit Propeties
* AuditEntryID (int)
* CreatedBy (string)
* CreatedDate (string)
* EntitySetName (string)
* EntityTypeName (string)
* State (AuditEntryState)
* StateName (string)
* Properties (array)
* RequestId (string)
***
