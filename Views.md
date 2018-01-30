### Table of Contents
* [Summary](#summary)
* [Embedded Views](#embedded-views)
* [Localization](#localization)

*** 

### Summary
Nano contains embedded views for Index, Details, Create, Update and Delete.  

The views provides a simple web interface for administering models implementing by ```DefaultController<TEntity, TCriteria>```. They can be overridden i your own applications, to provide a customized more user-friendly interface.  

The ```HomeController``` is also associated with embedded views in Nano. That includes views for Index and Error actions. 

### Localization
Nano will return localized views, for a supported cultures, defined in ```AppOptions```. if no localized view can be found, or if no language is specified in the request, default culture is used.