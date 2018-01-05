Services act as repositories within an application.  

The ```IService``` interface contains methods for getting, querying, adding, updating and deleting models in the application. The ```BaseService<TContext>``` implements the interface, and ensures data is stored and retrieved through the 
data context defined by the generic class parameter.  

The ```DefaultService``` derives from ```BaseService<DefaultDbContext>```. and the ```DefaultDbContext``` contains overridden methods for saving changes, featuring eventing by annotation and custom extensions for entity framework.  

The Nano service implementation follow the ```UnitOfWork``` pattern.

### Data Context
Furthmore, as both ```DbContext```, ```BaseDbContext``` and ```DefaultDbContext```











### Eventing













