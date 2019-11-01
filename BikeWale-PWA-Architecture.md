## Server Side PWA Architecture
Server-side rendering allows you to pre-render the initial state of your React components server-side. This speeds up initial page loads as users do not need to wait for all the JavaScript to load before seeing the web page. Also, for the time being, the crawlers are not that advanced to be relied upon for SEO when it comes to Javascript. Server side rendering takes care of that *might-impact-seo* concern. 

**Nuget** packages you will need:
* React.Web.Mvc4
* JavaScriptEngineSwitcher.Core
* JavaScriptEngineSwitcher.V8
* JavaScriptEngineSwitcher.V8.Native.win-x64.

*React.Web.Mvc4* will install *React.Core* and *React.Web* as its dependencies, so we do not need to separately install those. Also, make sure to install Microsoft Visual C++ Redistributable for Visual Studio 2017 (required by *Clearscript*). 

***
### ReactConfig.cs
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

So, *ReactConfig.cs* is kind-of bootstrap code which tells *ReactJS.net* to load all the relevant JavaScript files server-side. The JavaScript files of all the components you want to load and all their dependencies should be included here.
***
### Webpack
Since we are using **Webpack** with ReactJS.NET's server-side rendering, we need to follow certain steps to get it working correctly.
* create a separate bundle ("entry point") containing only the code required to perform server-side rendering. (Not Compulsory).
* Any components you would like to render server-side must be exposed globally so that *ReactJS.NET* can access them. This can be done by assigning properties to **global**. Even though **global** is not available in the browser, **Webpack** will add a shim that makes any assigned properties available in the global Javascript scope.

Let us see our "entry point" (ServerRouterWrapper.js)
```javascript
import React from 'react';
import ReactDOM from "react-dom";
import ReactDOMServer from "react-dom/server";
import {  StaticRouter , Route } from 'react-router-dom';
import ServerAppComponent from './ServerAppComponent';

class ServerRouterWrapper extends React.Component {
	
	render() {

		var url = this.props.Url;
    return (
        <StaticRouter location={url}>
          <ServerAppComponent childComponentProps={this.props}/>
        </StaticRouter>
     
    )
	}
}

global.React = React;
global.ReactDOM = ReactDOM;
global.ReactDOMServer = ReactDOMServer;
global.ServerRouterWrapper = ServerRouterWrapper;

```

If you are not exposing any of the above via *global*, you would probably get the error.
> [ReactNotInitialisedException: React has not been loaded correctly: missing (React, ReactDOM, ReactDOMServer).Please expose your version of React as global variables named 'React', 'ReactDOM', and 'ReactDOMServer', or enable the 'LoadReact'configuration option to use the built-in version of React.]
***
### Redux
The most important part, we do not have **Redux** server-side. The only purpose Redux serves on the Server side is providing the initial state to the App. This takes some processing and in order to avoid this processing cost, we dropped the idea of using **Redux** Server side. This adds on some complexity to the code. 
> One thing to keep in mind, we follow the [Container-Component](https://redux.js.org/basics/usage-with-react#presentational-and-container-components) pattern. The Containers are *Redux aware* while Components are not.