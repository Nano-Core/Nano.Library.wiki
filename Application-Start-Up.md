An application implementation, is essential the same as the ```startup.cs``` implementation.  

It's recommended to derive the implementation from ```DefaultApplication```, and optionally override methods as needed for further dependency injections and setup. It's recommended to use the application implementation shown below, and instead invoke ```ConfigureServices(...)``` on the ```WebHostBuilder``` in ```Program.Main()``` for additional registrations.  

The file location of the startup class, must be in the executing assembly, why nether the ```BaseApplication``` nor ```DefaultApplication``` can be used directly, and inherited implementation is required.
```csharp
using Microsoft.Extensions.Configuration;
using Nano.App;

namespace Org
{
    public class MyApplication : DefaultApplication 
    { 
        public MyApplication(IConfiguration configuration)
            : base(configuration)
        {

        }
    }
}
```
That's all. Nothing more required.