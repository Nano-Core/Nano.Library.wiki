This section defines the behavior of data storage in the application. Default values listed, except for ```ConnectionString``` that shows a template. Any valid connection-string is accepted.

### Config Section

**BatchSize**: The number of rows returned by data provider in each package.  
**UseAudit**: Enables or disables the use of audit transaction log.  
**UseMemoryCache**: Enables or disables the use of distributed memory cache.  
**UseSoftDeletetion**: Enables or disables soft deletion (entities are marked ```IsActive = false```.  
**ConnectionString**: The connection-string used to establish a connection to the data provider.  

### Config Section
The ```App``` section of the ```appsettings.json``` configuration file is shown below.  
Default values listed.  
```json
{
 "Data": {
    "BatchSize": "25",
    "UseAudit": true,
    "UseMemoryCache": true,
    "UseSoftDeletetion": true, 
    "ConnectionString": "Server=mysql;Database=myDb;Uid=myUser;Pwd=myPassword"
  },
}
```