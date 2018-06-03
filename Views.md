### Table of Contents
* [Summary](#summary)
* [Localization](#localization)

*** 

### Summary
Nano contains generic embedded views for Index, Details, Create, Update and Delete. The views provides a simple interface for all controller to manage the models of the application.

The ```HomeController``` is also associated with embedded views in Nano. That includes views for Index and Error actions. 

_**BE AWARE:** Not supported before version 2.0._

***

### Localization
Nano will return localized views, for a supported cultures, defined in ```AppOptions```. if no localized view can be found, or if no language is specified in the request, default culture is used.

***