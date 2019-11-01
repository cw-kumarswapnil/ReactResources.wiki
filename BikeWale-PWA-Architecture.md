## Server Side PWA Architecture
Server-side rendering allows you to pre-render the initial state of your React components server-side. This speeds up initial page loads as users do not need to wait for all the JavaScript to load before seeing the web page. Also, for the time being, the crawlers are not that advanced to be relied upon for SEO when it comes to Javascript. Server side rendering takes care of that *might-impact-seo* concern. 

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

* `[assembly: WebActivatorEx.PreApplicationStartMethod(typeof(Bikewale.ReactConfig), "Configure")]` : It gives you a way of hooking into several application start and application shutdown events WITHOUT having to change any existing code files (previously you had to edit Globals.asax.cs). So, you do not need to write `ReactConfig.Configure()` in *Global.asax.cs* file to execute this piece of code.
* `SetLoadReact(false)` : Sets whether the built-in version of React is loaded. If false, you must provide your own version of React. This makes the React version which is there in *package.json* to be used both server and client side, hence kind of less up-gradation and consistency overhead.
* `SetLoadBabel(false)` : Sets whether Babel is loading.  Disabling the loading of Babel can improve startup performance.
Since, we are using **Webpack** for transpilation, we do not need this option set as true.
* `SetReuseJavaScriptEngines(true)` : Sets whether JavaScript engines should be reused across requests.
* Via *ReactConfig.js*, we handle the [Registration of JS Engines](https://github.com/Taritsyn/JavaScriptEngineSwitcher/wiki/Registration-of-JS-engines). *ReactJS.net* takes care of their [instantiaton](https://github.com/reactjs/React.NET/blob/master/src/React.Core/JavaScriptEngineFactory.cs#L274).

So, *ReactConfig.js* is kind-of bootstrap code which enables us to use *ReactJS.net* API's for creating React Components Server side. Now, we are ready to use *ReactJS.net* for Server Side Rendering.