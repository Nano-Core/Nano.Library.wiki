Nano configuration is defined through the .NET Core configuration file - ```appsettings.json```.  

The majority of variables is associated with a default, and may be omitted. It's recommended to keep all variables, for added clarity within configuration. Variables may be overridden, by use of environmental variables. Defining an environmental variable having the same path|name, as the config file counterpart, will override it's value. 

When building the ```WebHost```, the configuration is initialized and config option registered.  
When invoking ```ConfgureApp<MyApplication>()``` in the ```Main()``` method of ```program.cs```, as explained in the [[Application]] page, the  ```appsettings.json``` is loaded into an instance of ```IConfiguration```, and services related to configuration are registered - ready to be injected throughout the application.  

For a complete configuration sample, see [Appendix: appsettings.json](app-settings).