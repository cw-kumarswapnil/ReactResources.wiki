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

This, *Container-Component* pattern and *Redux-Unavailale-Server-Side*, enforces us to use separate App components, namely `App` and `ServerAppComponent`. Let us see the differences between these two:
* ServerAppComponent.js
```javascript
class ServerAppComponent extends React.Component {

    render() {
        return (
		  <div>
			<Navigation/>      
				<div className="body-content">
					<Switch>
	                                    <Route exact path='/m/(news|expert-reviews)/' component={() => (<ArticleListComponent {...this.props.childComponentProps}/>)}/>
	                                </Switch>
				</div>
			<NavigationDrawer {...this.props.childComponentProps}/>
			<div id="peripheralComponents">			
			</div>
			<div className="blackOut-window"></div>
		  </div>
		)
	}
}
			
module.exports = ServerAppComponent
```
* Routes.js [Imported by App.js]
```javascript
const NewsDetailUC  = lazy(() => import(/* webpackChunkName: "newsBundle" */ '../components/News/NewsDetailContainer'));
export default function() {
	return(
        <Suspense fallback={<div>Loading...</div>}>
            <Switch>  
                <Route exact path='/m/news/:basicId(\d+)-:title.html' component={NewsDetailUC} />)} />
                <Route exact path='/m/expert-reviews/:title-:basicId(\d+).html' component={NewsDetailUC} />)} />
            </Switch>
         </Suspense>
    );
}

```

We are using `ArticleDetailComponent` in `ServerAppComponent.js` whereas `NewsDetailContainer` in `App.js`. This is same for every route, we have a component and a respective container. The component is used *server-side* while the container is used *client-side*. So, next time you create a container out of a component (using [connect](https://react-redux.js.org/api/connect)), make sure it is out of server side execution scope, or else you would get some obscure, totally unrelated error which might be hard to figure out quickly.
***
### The Rendering
ReactJS.net provides [HTML extension method](https://github.com/reactjs/React.NET/blob/7ed661e4fb4def2d35e3510d1be643ac0aa7006c/src/React.AspNet/HtmlHelperExtensions.cs#L61) which we can use to render components in our `view`. But since rendering requires processing and does not make sense for every request a client initiates, we need to cache the result. For this, we tweaked this method and brought it to our logic layer where we can then cache the result.
* NewsDetailsPage.cs 
```cs
var storeJson = JsonConvert.SerializeObject(objData.ReduxStore);
objData.ServerRouterWrapper = PWACMSCacheRepository.GetNewsDetails(PwaCmsHelper.GetSha256Hash(storeJson), objData.ReduxStore.News.NewsDetailReducer, newsDetailReducer.ArticleDetailData.ArticleDetail.ArticleUrl, "root", "ServerRouterWrapper", "News");
objData.WindowState = storeJson;
```
* PWACMSCacheRepository.cs
```cs
outStr = new HtmlString(_cache.GetFromCache<string>(key, new TimeSpan(0, 0, _minsToCacheCms, 0), () => Convert.ToString(PWACMSData.GetNewsDetails(reducer, url, containerId, componentName, pageName))));
```
* PWACMSData.cs
```cs
public IHtmlString GetNewsDetails(PwaNewsDetailReducer reducer, string url, string containerId, string componentName, string pageName)
{
    dynamic props = new ExpandoObject();
    props.Url = url;
    props.ArticleDetailData = reducer.ArticleDetailData;
    props.RelatedModelObject = reducer.RelatedModelObject;
    props.NewBikesListData = reducer.NewBikesListData;
    props.ArticleWidgetData = reducer.ArticleWidgetData;
    renderedHtml = React(componentName, props, containerId: containerId);
}
 private IHtmlString React<T>(
            string componentName,
            T props,
            string htmlTag = null,
            string containerId = null,
            bool clientOnly = false,
            bool serverOnly = false,
            string containerClass = null
        )
        {
            try
            {
                dynamic componentProps = props;
                componentProps.NavigationDrawerData = _reduxStoreFactory.InitializePwaReduxStore().NavigationDrawer;
                var reactComponent = Environment.CreateComponent(componentName, componentProps, containerId, clientOnly);
                if (!string.IsNullOrEmpty(htmlTag))
                {
                    reactComponent.ContainerTag = htmlTag;
                }
                if (!string.IsNullOrEmpty(containerClass))
                {
                    reactComponent.ContainerClass = containerClass;
                }
                var result = reactComponent.RenderHtml(clientOnly, serverOnly);
                return new HtmlString(result);
            }
            finally
            {
                Environment.ReturnEngineToPool();
            }
        }
```

Since we are passing the hash of the requested data (store) as cache key (see NewsDetailsPage.cs), it will get refreshed whenever the data changes and would result in rendering of the component again (and caching it again). The React() in `PWACMSData.cs` is copied from the `ReactJS.net`, [HTML Helper Extensions](https://github.com/reactjs/React.NET/blob/15227160a3eb415c12766d5f03bec2790a375dd9/src/React.Router/HtmlHelperExtensions.cs).

That's it. Hit the page and admire the server-rendered beauty.

Todo : Flow diagram