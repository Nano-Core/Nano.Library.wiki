Data section of ```appsettings.json```, and description of variables.  
Default values listed.  

***

### Section
```json
"Data": {
  "BatchSize": "25",
  "BulkBatchSize": "500",
  "BulkBatchDelay": "1000",
  "UseAudit": true,
  "UseMemoryCache": true,
  "UseSoftDeletetion": true, 
  "UseCreateDatabase": true,
  "ConnectionString": "Server={host};Database={database};Uid={user};Pwd={password}"
}
```

***

### Variables
**```BatchSize```**  
The number of rows returned by data provider in each package.  

**```BulkBatchSize```**  
The number of rows executed in each batch of a bulk operation.

**```BulkBatchDelay```**  
The delay in milliseconds between batches of a bulk operation.  

**```UseAudit```**  
Enables or disables the use of audit transaction log.  

**```UseMemoryCache```**  
Enables or disables the use of distributed memory cache.  

**```UseSoftDeletetion```**  
Enables or disables soft deletion.  
When invoking methods for deleting entities, instead of actually remove the data, the entity is marked as inactive (```IsActive = false```).  

**```UseCreateDatabase```**  
Enables or disables the creation of the initial database on startup.

**```ConnectionString```**  
The connection-string used to establish a connection to the data provider.  
A template for a connection-string is shown in the sample below. Any valid connection-string may be used.

***