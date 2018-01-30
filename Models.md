Models represents data points in the application.   

#### Table of Contents
* [Summary](#summary)
* [Object Model](#object-model)
* [Data Mappings](#data-mappings)
* [Import Annotations](#import-annotations)
* [Eventing Annotations](#eventing-annotations)
* [Validation Annotations](#validation-annotations)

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

Most of the other interfaces defines the kind of operation is supported by the model. The repository pattern implemented by ```IService```, expects models to implements the interfaces associated with the create, read, update and delete (CRUD) operations. See [[Services]] for further details on operations used with models.  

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

The features is mostly used when operating with in-memory databases, and data should be seeded every time the application starts up.  

##### Sample Implementation
```csharp
using Nano.Data.Attributes;
using Nano.Models;

[Import(url)]
public class MyEntity : DefaultEntity
{

}
```

***

### Eventing Annotations
Many situations in building micro-services, demands one service to publish and other service subscribing to an event. This isn't revolutionary, and popularly referred to as public / subscribe pattern within message queuing. Often, and when the business domain is divided correctly, the interchange of information between services, can be limited to a notification of a change to a model.  

Nano supports model annotation, for automatic event handling for publish and subscribe.  
In it's essence, the annotations can be perceived as a foreign-key constraint between services.

##### Entity Event.
The entity event, defines the data send or received when using eventing annotations.
```csharp
public class EntityEvent
{
    public virtual object Id { get; set; }
    public virtual string RoutingKey { get; set; }
    public virtual EntityState State { get; set; }
}
```



##### Publish
When annoting with the ```PublishAttribute```, the model will be published through the registered ```IEventingProvider``` dependency. 
```csharp
[Publish]
public class MyEntity : DefaultEntity
{

}
```



##### Subscribe
The ```SubscribeAttribute``` ensures a published ```EntityEvent``` is received by the subscribing service.
```csharp
[Subscribe]
public class MyEntity : DefaultEntity
{

}
```
When a service receives an annotated event that is subscribes to, the build-in ```EntityEventHandler``` is instantiated and its ```CallbackAsync(...)``` is invoked. The handler resolves the ```IService``` dependency, and changes the event accordingly. The service needs a model with the same name, and will share the same primary key. The benefit is that each of the services using a particular model, can associate their own data points as needed, and the same global identifier remains across all services.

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