### Table of Contents
* [Summary](#summary)
* [Configuration](#configuration)
* [Injected Services](#injected-services)

*** 

### Summary
The ```WebApplication``` derives from ```DefaultApplication```.  
As the names states, the implementation is for web based applications.  

##### Sample implementation
```csharp
public class Program
{
    public static void Main()
    {
        WebApplication
            .ConfigureApp()
            .ConfigureServices(x =>
            {
                // Additional dependencies...
            })
            .Build()
            .Run();
    }
}
```

*** 

### Configuration
The ```Web``` section of the configuration defines behavior related to the application. The section is deserialized into an instance of ```WebOptions```, and injected as dependency during startup, thus available for injection throughout the application.  

See [Appendix - App Settings](app-settings) for details about the web section and the meaning of the variables.

##### Web Section
```json
  "Web": {
    "CompatabilityVersion": "Version_2_2", 
    "Hosting": {
      "Root": "api",
      "Ports": [
      ],
      "PortsHttps": [
      ],
      "AllowedOrigins": [
      ],
      "UseHttpsRewrite": false,
      "UseHttpsRequired": false,
      "UseForwardedHeaders": true, 
      "UseResponseCompression": true, 
      "Hsts": {
        "IsEnabled": false, 
        "MaxAge": null,
        "UsePreload": false,
        "IncludeSubdomains": false 
      },
      "Cache": {
        "IsEnabled": true, 
        "MaxSize": 1024,
        "MaxBodySize": 102400,
        "MaxAge": "00:20:00"
      },
      "Robots": {
        "IsEnabled": false, 
        "UseNoIndex": false,
        "UseNoFollow": false,
        "UseNoSnippet": false,
        "UseNoArchive": false,
        "UseNoOdp": false,
        "UseNoTranslate": false,
        "UseNoImageIndex": false
      },
      "Session": {
        "IsEnabled": true, 
        "Timeout": "00:20:00"
      },
      "ReferrerPolicyHeader": "Disabled",
      "FrameOptionsPolicyHeader": "Disabled",
      "XssProtectionPolicyHeader": "Disabled",
      "UseHealthCheck": true,
      "UseHealthCheckUI": true,
      "Certificate": {
        "Path": null,
        "Password": null
      }
    },
    "Documentation": {
      "Contact": {
        "Name": null,
        "Email": null,
        "Url": null
      },
      "License": {
        "Name": null,
        "Url": null
      }
    }
  }
```

*** 

### Injected Services
When building the ```WebHost```, dependencies related to hosting is configured and initialized. This evolves around defining the hosting process, registering urls, managing environments, and so on.  

Nano configures the following, when building the ```WebHost```.
* Using kestrel, ```.UseKestrel()```
* Setting content root, ```.UseContentRoot(path)```
* Setting environment, ```.UseEnvironment(environment)```
* Registering configuration instance, ```.UseConfiguration(configuration)```
* Registering url's, ```.UseUrls(urls)```
* Configuring shutdown timeout, ```.UseShutdownTimeout(10)```
* Enabling capture startup errors, ```.CaptureStartupErrors(true)```
 
Additionally, Nano initializes and configures common application dependencies, for services like 
* Session
* Logging
* Versioning
* Localization
* Documentation
* Exception Handling
* And More

For a full list of services and dependencies, see [[Injected Dependencies]]

***