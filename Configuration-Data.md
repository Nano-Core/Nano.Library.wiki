This section defines the behavior of data storage in the application.  

The ```Data``` section of the configuration is loaded into and instance of ```DataOptions```, and added as singleton dependency in the ```IServiceCollection``` during application initialization.  

### Variables
**```BatchSize```**  
The number of rows returned by data provider in each package.  

**```UseAudit```**  
Enables or disables the use of audit transaction log.  

**```UseMemoryCache```**  
Enables or disables the use of distributed memory cache.  

**```UseSoftDeletetion```**  
Enables or disables soft deletion.  
When invoking methods for deleting entities, instead of actually remove the data, the entity is marked as inactive (```IsActive = false```(.  

**```ConnectionString```**  
The connection-string used to establish a connection to the data provider.  
A template for a connection-string is shown in the sample below. Any valid connection-string may be used.  

### Config Section
The ```Data``` section of the ```appsettings.json``` configuration file is shown below.  
Default values listed.  
```json
{
 "Data": {
    "BatchSize": "25",
    "UseAudit": true,
    "UseMemoryCache": true,
    "UseSoftDeletetion": true, 
    "ConnectionString": "Server={host};Database={database};Uid={userId};Pwd={password}"
  },
}
```