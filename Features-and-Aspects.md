Nano consists of features .  
Nano features a lot of features, commonly required and used by applications.  
This ranges from data context interface, logging, configuration, documentation, services, routing, versioning, controllers and much more. Below is a non-exhausted list of features covered by Nano.

#### Providers
* Data  // Data storage provider and model to data context mapping.
* Logging // Logging provider and output sink.
* Eventing // Message queuing. Publish / subscribe topology. 

### Nano Classes
* Application // Startup class (```startup.cs```).
* Controllers // Application http endpoints.
* Services // Generic service, unit-of-work pattern, scoped transaction, annotation eventing publication, 
* Data Context // Repository implementation, storage integration (CRUD), model mapping registration.
* Models // The entities of the application.
* Models Mappings // The mappings of models and their properties to the data context.
* Query Criteria // The contract for querying models of a controller. Includes Pagination, Ordering and custom Criteria implementation.
* 

#### Features
* Session Management 
* Swagger Documentation 
* Request / Response Compression (Gzip) 
* Http Extensions  
* Http Trace Identifier 
* Localization (Request, VIew, etc) 
* Models, Controllers, Repositories (unit-of-work)
* Model State validation 
* Query Criteria Expressions.
* Database integration
* Exception Handling (Logging) - http Status code  
* Content Type Support (Json, xml, html, text) 
* Security
* and more 