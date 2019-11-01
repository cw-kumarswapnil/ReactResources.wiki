## Server Side PWA Architecture
**Nuget** packages you will need:
* React.Web.Mvc4
* JavaScriptEngineSwitcher.Core
* JavaScriptEngineSwitcher.V8
* JavaScriptEngineSwitcher.V8.Native.win-x64.

*React.Web.Mvc4* will install *React.Core* and *React.Web* as its dependencies, so we do not need to separately install those. Also, make sure to install Microsoft Visual C++ Redistributable for Visual Studio 2017 (required by *Clearscript*). 

***
When you will install React.Web.Mvc4, it will add *ReactConfig.cs* file in *App_Start* folder.
```cs
using JavaScriptEngineSwitcher.Core;
using JavaScriptEngineSwitcher.V8;
using React;
using Bikewale.Utility;

[assembly: WebActivatorEx.PreApplicationStartMethod(typeof(Bikewale.ReactConfig), "Configure")]

namespace Bikewale
{
    public static class ReactConfig
    {
        public static void Configure()
        {
            int minSize = BWConfiguration.Instance.MinEnginePoolSize;
            int maxSize = BWConfiguration.Instance.MaxEnginePoolSize;

            JsEngineSwitcher.Current.DefaultEngineName = V8JsEngine.EngineName;
            JsEngineSwitcher.Current.EngineFactories.AddV8();

            ReactSiteConfiguration.Configuration
              .SetLoadBabel(false)
              .SetLoadReact(false)
              .SetUseDebugReact(false)
              .AddScriptWithoutTransform("~/UI/pwa/server/server.bundle.js")
              .SetStartEngines(minSize)
              .SetMaxEngines(maxSize)
              .SetReuseJavaScriptEngines(true)
              ;

        }
    }
}
```
The Code you see above is not the default file, its been modified based on our preferences. Now, let us understand what those preferences are: