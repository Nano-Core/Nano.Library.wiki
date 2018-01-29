The application part, involves defining, building and executing the ```WebHost``` running the application.  

The interface ```IApplication``` defines an application, registered as singleton dependency when building the ```WebHost```.  

The class ```BaseApplication``` is a base abstract implementation of ```IApplication```. Most importantly, it contains a static method ```ConfigureApp<TApplication>()```, that initializes all providers and dependencies required. The ```appsettings``` configuration file allows for control the registered services and their behavior. More about that later...  

The ```DefaultApplication``` derives directly from ```BaseApplication<IConfiguration>```, using the default Microsoft ```IConfiguration``` as generic parameter type. It has concrete implementations of all members from ```IApplication``` / ```BaseApplication<TApplication>```.