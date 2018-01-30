#### Import
```DataImportAttribute(Uri)``` 


Models, also referred to as entities, are data points in the application. They are mapped to tables, and their properties to columns, in the database. Nothing about that is different from regular applications, though Nano provides a set of abstractions and interfaces, to define the outline and control the behavior of the models.  

Depicted below, is a diagram showing the structure of Nano object model, from which application models can be derived and defined. Throughout the next sections, the key aspects of models in Nano is thoroughly explained. As always, when building the data model, emphasize on mapping the in-real-life objects as closely as possible, in the application. Remember, the system has to reflect the business, and not the business conforming to the system.  

### Model Interfaces
Each operation requires a model to implementing an interface for allowing to use the method. For ```IEntityCreatable``` is required for a model to be passed to the ```IService.Add(...)```. ```DefaultEntity``` implements all required interfaces, which ```IEntityCreatable```, ```IEntityUpdatable``` and ```IEntityDeletable```. That way it's possible to implement read-only models.  

![adsda](https://raw.githubusercontent.com/wiki/Nano-Core/Nano.Library/Images/Models-Interfaces.png)

### Model Class Abstractions
![adsda](https://raw.githubusercontent.com/wiki/Nano-Core/Nano.Library/Images/Models-Classes.png)
