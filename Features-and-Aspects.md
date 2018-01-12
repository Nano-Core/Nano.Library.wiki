Nano consists of features .  
Nano features a lot of features, commonly required and used by applications.  
This ranges from data context interface, logging, configuration, documentation, services, routing, versioning, controllers and much more. Below is a non-exhausted list of features covered by Nano.

#### Providers
* Data - Data storage provider and model to data context mapping.
* Logging - Logging provider and output sink.
* Eventing - Message queuing. Publish / subscribe topology. 

#### Application (Nano)
* Application - Startup class, ```startup.cs```. Derive from ```DefaultApplication```.
* Controllers - Application http endpoints. Derive from ```DefaultController```.
* Services - Generic service interface interacting with the data context. Unit-of-work pattern, scoped transaction, annotated event publication.
* Data Context - Repository implementation, storage integration (CRUD), model mapping registration. Derive from ```DefaultDbContext```.
* Models - The entities of the application. Derive from ```DefaultEntity```.
* Models Mappings - The mappings of models and their properties to the data context. Derive from ```DefaultEntityMapping```.
* Query Criteria - The contract for querying models of a controller. Includes Pagination, Ordering and custom Criteria implementation. Derive from ```DefaultQueryCriteria```.




#### Features
* Session Management 
* Swagger Documentation 
* Request / Response Compression (Gzip) 
* Http Extensions  
* Http Request Id Middleware 
* Localization (Request, VIew, etc) 
* Models, Controllers, Repositories (unit-of-work)
* Model State validation 
* Query Criteria Expressions.
* Database integration
* Exception Handling (Logging) - http Status code  
* Content Type Support (Json, xml, html, text) 
* Security
* and more 