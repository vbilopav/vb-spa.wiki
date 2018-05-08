TOC

***

[0. Introduction](/vbilopav/vb-spa/wiki/0.-Introduction)
- [Single Page Applications](/vbilopav/vb-spa/wiki/0.-Introduction#single-page-applications)
- [Classic Web Application model](/vbilopav/vb-spa/wiki/0.-Introduction#classic-web-application-model)
- [Advanced / Evolved Web Application Model](/vbilopav/vb-spa/wiki/0.-Introduction#advanced--evolved-web-application-model)
- [Single Page Application Model](/vbilopav/vb-spa/wiki/0.-Introduction#single-page-application-model)
- [Framework components](/vbilopav/vb-spa/wiki/0.-Introduction#framework-components)
    - [URL Router](/vbilopav/vb-spa/wiki/0.-Introduction#url-router)
    - [View Engine](/vbilopav/vb-spa/wiki/0.-Introduction#view-engine)
    - [Template Engine](/vbilopav/vb-spa/wiki/0.-Introduction#template-engine)
    - [Model Binder](/vbilopav/vb-spa/wiki/0.-Introduction#model-binder)
- [Common myths](/vbilopav/vb-spa/wiki/0.-Introduction#common-myths)
    - [Myth 1. SPA applications are only for small tool-like web application, not appropriate for big web application like news portals or blogs that serve hundred thousands of users.](/vbilopav/vb-spa/wiki/0.-Introduction#myth-1-spa-applications-are-only-for-small-tool-like-web-application-not-appropriate-for-big-web-application-like-news-portals-or-blogs-that-serve-hundred-thousands-of-users)
    - [Myth 2. SPA applications are heavy, initial download is huge.](/vbilopav/vb-spa/wiki/0.-Introduction#myth-2-spa-applications-are-heavy-initial-download-is-huge)
    - [Myth 3. SPA applications are not scalable.](/vbilopav/vb-spa/wiki/0.-Introduction#myth-3-spa-applications-are-not-scalable)
    - [Myth 4. SPA applications are expensive.](/vbilopav/vb-spa/wiki/0.-Introduction#myth-4-spa-applications-are-expensive)
    - [Myth 5. SPA applications have complicated and sophisticated security schema.](/vbilopav/vb-spa/wiki/0.-Introduction#myth-5-spa-applications-have-complicated-and-sophisticated-security-schema)
    - [Myth 6. SPA applications are complicated to build.](https://github.com/vbilopav/vb-spa/wiki/0.-Introduction#myth-6-spa-applications-are-complicated-to-build)

***

[1. Modularity](/vbilopav/vb-spa/wiki/1.-Modularity)
- [Intro](/vbilopav/vb-spa/wiki/1.-Modularity#intro)
- [Ok, so, how does it work?](/vbilopav/vb-spa/wiki/1.-Modularity#ok-so-how-does-it-work)
- [Module loader known limitations](/vbilopav/vb-spa/wiki/1.-Modularity#module-loader-known-limitations)

***

[2. Template engine](/vbilopav/vb-spa/wiki/2.-Template-engine)
- [Intro](/vbilopav/vb-spa/wiki/2.-Template-engine#intro)
- [So, how does it works?](/vbilopav/vb-spa/wiki/2.-Template-engine#so-how-does-it-works)
    - [Passing values](/vbilopav/vb-spa/wiki/2.-Template-engine#passing-values)
    - [Template helpers](/vbilopav/vb-spa/wiki/2.-Template-engine#template-helpers)
        - [Template helper `name`](/vbilopav/vb-spa/wiki/2.-Template-engine#template-helper-name)
        - [`forEach` helper](/vbilopav/vb-spa/wiki/2.-Template-engine#foreach-helper)
        - [`if` helper](/vbilopav/vb-spa/wiki/2.-Template-engine#if-helper)    
    - [Template imports and template composition](/vbilopav/vb-spa/wiki/2.-Template-engine)
    - [Local (temporary) helpers](/vbilopav/vb-spa/wiki/2.-Template-engine#local-temporary-helpers)
    - [Debugging templates](/vbilopav/vb-spa/wiki/2.-Template-engine#debugging-templates)

***

[3. Cross origin modules](/vbilopav/vb-spa/wiki/3.-Cross-origin-modules)
- [Intro](/vbilopav/vb-spa/wiki/3.-Cross-origin-modules#intro)
- [So, how does it work?](/vbilopav/vb-spa/wiki/3.-Cross-origin-modules#so-how-does-it-work)

***

[4. Client Router](/vbilopav/vb-spa/wiki/4.-Client-Router)
- [Intro](/vbilopav/vb-spa/wiki/4.-Client-Router#intro)
- [Ok, so have does it work?](/vbilopav/vb-spa/wiki/4.-Client-Router#ok-so-have-does-it-work)
- [Router class](/vbilopav/vb-spa/wiki/4.-Client-Router#router-class)
    - [constructor options](/vbilopav/vb-spa/wiki/4.-Client-Router#constructor-options)
        - [`event navigate({router, route, params})`](/vbilopav/vb-spa/wiki/4.-Client-Router#event-navigaterouter-route-params)
        - [`event leave({router, route})`](/vbilopav/vb-spa/wiki/4.-Client-Router#event-leaverouter-route)
        - [`event error({router, uri})`](/vbilopav/vb-spa/wiki/4.-Client-Router#event-errorrouter-uri)
        - [`hash`](/vbilopav/vb-spa/wiki/4.-Client-Router#hash)
        - [`test`](/vbilopav/vb-spa/wiki/4.-Client-Router#test)
        - [`routes`](/vbilopav/vb-spa/wiki/4.-Client-Router#routes)
    - [`.start()`](/vbilopav/vb-spa/wiki/4.-Client-Router#start)
    - [`.navigate(location)`](/vbilopav/vb-spa/wiki/4.-Client-Router#navigatelocation)
    - [`.reveal(location)`](/vbilopav/vb-spa/wiki/4.-Client-Router#reveallocation)
    - [`.getData()`](/vbilopav/vb-spa/wiki/4.-Client-Router#getdata)
    - [`.useViewManager(viewManager)`](/vbilopav/vb-spa/wiki/4.-Client-Router#useviewmanagerviewmanager)

***

[5. View Engine](/vbilopav/vb-spa/wiki/5.-View-Engine)
- [Intro](/vbilopav/vb-spa/wiki/5.-View-Engine#intro)
- [How it works?](/vbilopav/vb-spa/wiki/5.-View-Engine#how-it-works)
    - [Text templates](/vbilopav/vb-spa/wiki/5.-View-Engine#text-templates)
    - [Parametrized text templates](/vbilopav/vb-spa/wiki/5.-View-Engine#parametrized-text-templates)
        - [Dependency injection in parametrized templates](/vbilopav/vb-spa/wiki/5.-View-Engine#dependency-injection-in-parametrized-templates)
        - [Sending data context to parametrized templates](/vbilopav/vb-spa/wiki/5.-View-Engine#sending-data-context-to-parametrized-templates)
        - [Returning promises in `paramsMap`](/vbilopav/vb-spa/wiki/5.-View-Engine#returning-promises-in-paramsmap)
    - [Class modules](/vbilopav/vb-spa/wiki/5.-View-Engine#class-modules)
        - [`constructor({id, element, options}, ...injected)`](/vbilopav/vb-spa/wiki/5.-View-Engine#constructorid-element-options-injected)
            - [`id`](/vbilopav/vb-spa/wiki/5.-View-Engine#id)
            - [`element`](/vbilopav/vb-spa/wiki/5.-View-Engine#element)
            - [`options`](/vbilopav/vb-spa/wiki/5.-View-Engine#options)
            - [`...injected`](/vbilopav/vb-spa/wiki/5.-View-Engine#injected)
        - [Methods `render({params, element})` and `change({params, element})`](/vbilopav/vb-spa/wiki/5.-View-Engine#methods-renderparams-element-and-changeparams-element)
        - [Resolving promises and `async` and `await`](/vbilopav/vb-spa/wiki/5.-View-Engine#resolving-promises-and-async-and-await)
        - [Events `rendered({params, element})` and `changed({params, element})`](/vbilopav/vb-spa/wiki/5.-View-Engine#events-renderedparams-element-and-changedparams-element)
    - [Declarative code in modules](/vbilopav/vb-spa/wiki/5.-View-Engine#declarative-code-in-modules)

***

[6. HTML Element Extensions](/vbilopav/vb-spa/wiki/6.-HTML-Element-Extensions)
- [Intro](/vbilopav/vb-spa/wiki/6.-HTML-Element-Extensions#intro)
- [Extensions](/vbilopav/vb-spa/wiki/6.-HTML-Element-Extensions#extensions)
    - [`find`](/vbilopav/vb-spa/wiki/6.-HTML-Element-Extensions#find)
    - [`findAll`](/vbilopav/vb-spa/wiki/6.-HTML-Element-Extensions#findall)
    - [`show`](/vbilopav/vb-spa/wiki/6.-HTML-Element-Extensions#show)
    - [`hide`](/vbilopav/vb-spa/wiki/6.-HTML-Element-Extensions#hide)
    - [`html`](/vbilopav/vb-spa/wiki/6.-HTML-Element-Extensions#html)
    - [`append`](/vbilopav/vb-spa/wiki/6.-HTML-Element-Extensions#append)
    - [`appendTo`](/vbilopav/vb-spa/wiki/6.-HTML-Element-Extensions#appendto)
    - [`addClass`](/vbilopav/vb-spa/wiki/6.-HTML-Element-Extensions#addclass)
    - [`removeClass`](/vbilopav/vb-spa/wiki/6.-HTML-Element-Extensions#removeclass)
    - [`on`](/vbilopav/vb-spa/wiki/6.-HTML-Element-Extensions#on)
    - [`off`](/vbilopav/vb-spa/wiki/6.-HTML-Element-Extensions#off)

***

[7. JavaScript and HTML Mixing](/vbilopav/vb-spa/wiki/7.-JavaScript-and-HTML-Mixing)
- [Intro](https://github.com/vbilopav/vb-spa/wiki/7.-JavaScript-and-HTML-Mixing#intro)
- [Ok, so how does it work?](/vbilopav/vb-spa/wiki/7.-JavaScript-and-HTML-Mixing#ok-so-how-does-it-work)

***

[8. Model Binding](/vbilopav/vb-spa/wiki/8.-Model-Binding)
- [Intro](/vbilopav/vb-spa/wiki/8.-Model-Binding#intro)
- [So, how does it work?](/vbilopav/vb-spa/wiki/8.-Model-Binding#so-how-does-it-work)
    - [Declarative binding](/vbilopav/vb-spa/wiki/8.-Model-Binding#declarative-binding)
    - [Binding context](/vbilopav/vb-spa/wiki/8.-Model-Binding#binding-context)
    - [Programmatic binding](/vbilopav/vb-spa/wiki/8.-Model-Binding#programmatic-binding)

***

[9. Directory structure](/vbilopav/vb-spa/wiki/9.-Directory-structure)
- [Intro](/vbilopav/vb-spa/wiki/9.-Directory-structure#intro)
- [Directory structure](/vbilopav/vb-spa/wiki/9.-Directory-structure#directory-structure)

***

[10. Page anatomy and application structure](/vbilopav/vb-spa/wiki/10.--Page-anatomy-and-application-structure)
- [Application structure](/vbilopav/vb-spa/wiki/10.--Page-anatomy-and-application-structure#application-structure)
    - [`index.html` dependencies](/vbilopav/vb-spa/wiki/10.--Page-anatomy-and-application-structure#indexhtml-dependencies)
    - [`index.html` anatomy](/vbilopav/vb-spa/wiki/10.--Page-anatomy-and-application-structure#indexhtml-anatomy)
        - [Setting up basic application configuration in page head](/vbilopav/vb-spa/wiki/10.--Page-anatomy-and-application-structure#setting-up-basic-application-configuration-in-page-head)
        - [Including style sheet files](/vbilopav/vb-spa/wiki/10.--Page-anatomy-and-application-structure#including-style-sheet-files)
        - [Feature detection script and loading screen](/vbilopav/vb-spa/wiki/10.--Page-anatomy-and-application-structure#feature-detection-script-and-loading-screen)
        - [Application container](/vbilopav/vb-spa/wiki/10.--Page-anatomy-and-application-structure#application-container)
        - [Loading and configuring default module loader](/vbilopav/vb-spa/wiki/10.--Page-anatomy-and-application-structure#loading-and-configuring-default-module-loader)
    - [Application entry point - `main` module](/vbilopav/vb-spa/wiki/10.--Page-anatomy-and-application-structure#application-entry-point---main-module)
    - [Application module - `app` module](/vbilopav/vb-spa/wiki/10.--Page-anatomy-and-application-structure#application-module---app-module)

***

[11. Build system](/vbilopav/vb-spa/wiki/11.-Build-system)
- [Intro](/vbilopav/vb-spa/wiki/11.-Build-system#intro)
- [How does it work?](/vbilopav/vb-spa/wiki/11.-Build-system#how-does-it-work)
    - [Directory and file structure](/vbilopav/vb-spa/wiki/11.-Build-system#directory-and-file-structure)
    - [Multistage build](/vbilopav/vb-spa/wiki/11.-Build-system#multistage-build)
    - [Build tool options](/vbilopav/vb-spa/wiki/11.-Build-system#build-tool-options)
    - [Configuration files](/vbilopav/vb-spa/wiki/11.-Build-system#configuration-files)

***

[12. Build tool main configuration](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration)
- [Main configuration file](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#main-configuration-file)
- [Main configuration values](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#main-configuration-values)
    - [`sourceDir: "../"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#sourcedir-)
    - [`buildDir: "./build"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#builddir-build)
    - [`targetDir: null`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#targetdir-null)
    - [`autoTargetDirExp: "..."`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#autotargetdirexp-)
    - [`copy: "all"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#copy-all)
    - [`scriptsVersion: ""`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#scriptsversion-)
    - [`index: {...}`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#index-)
    - [`index.sourceFile: "index.html"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#indexsourcefile-indexhtml)
    - [`index.targetFile: "index.html"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#indextargetfile-indexhtml)
    - [`index.minify: "{...}"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#indexminify-)
    - [`index.globalObject: "{...}"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#indexglobalobject-)
    - [`index.globalObject.scriptContainerId: "_spa"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#indexglobalobjectscriptcontainerid-_spa)
    - [`index.globalObject.name: "_spa"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#indexglobalobjectname-_spa)
    - [`index.globalObject.mode: "always"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#indexglobalobjectmode-always)
    - [`index.globalObject.expression: "..."`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#indexglobalobjectexpression-)
    - [`libs: {...}`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#libs-)
    - [`libs.sourceDir: "libs"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#libssourcedir-libs)
    - [`libs.targetDir: "libs"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#libstargetdir-libs)
    - [`libs.minify: true`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#libsminify-true)
    - [`libs.minifyJsOptions: null`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#libsminifyjsoptions-null)
    - [`libs.minifyEsOptions: null`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#libsminifyesoptions-null)
    - [`libs.minifyEngine: "uglify-js"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#libsminifyengine-uglify-js)
    - [`css: {...}`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#css-)
    - [`css.sourceDir: "css"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#csssourcedir-css)
    - [`css.targetDir: "css"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#csstargetdir-css)
    - [`css.minify: true`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#cssminify-true)
    - [`css.bundle: {...}`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#cssbundle-)
    - [`css.bundle.targetFile: "default.css"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#cssbundletargetfile-defaultcss)
    - [`css.bundle.files: "all"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#cssbundlefiles-all)
    - [`css.index: {...}`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#cssindex-)
    - [`css.index.nameExp: "${this.index.targetFile}"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#cssindexnameexp-thisindextargetfile)
    - [`css.index.id: "_css"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#cssindexid-_css)
    - [`app: {...}`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#app-)
    - [`app.sourceDir: "app"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#appsourcedir-app)
    - [`app.targetDir: "app"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#apptargetdir-app)
    - [`app.sysPath: "spa"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#appsyspath-spa)
    - [`app.minify: true`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#appminify-true)
    - [`app.minifyInlineHtml: true`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#appminifyinlinehtml-true)
    - [`app.minifyEngine: "auto"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#appminifyengine-auto)
    - [`app.minifyJsOptions: null`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#appminifyjsoptions-null)
    - [`app.minifyEsOptions: null`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#appminifyesoptions-null)
    - [`app.htmlMinifierOptions: {...}`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#apphtmlminifieroptions-)
    - [`app.moduleBundles: {...}`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#appmodulebundles-)
    - [`app.moduleBundles['main']: {...}`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#appmodulebundlesmain-)
    - [`app.moduleBundles['main'].includes: "all"`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#appmodulebundlesmainincludes-all)
    - [`app.moduleBundles['main'].excludes: [...]`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#appmodulebundlesmainexcludes-)
    - [`app.moduleBundles['main'].entryPoint: true`](/vbilopav/vb-spa/wiki/12.-Build-Tool-Main-Configuration#appmodulebundlesmainentrypoint-true)

***

[13. Configuration for application directories](/vbilopav/vb-spa/wiki/13.-Configuration-for-application-directories)
- [Intro](/vbilopav/vb-spa/wiki/13.-Configuration-for-application-directories#intro)
- [Configuration for `app` directory files](/vbilopav/vb-spa/wiki/13.-Configuration-for-application-directories#configuration-for-app-directory-files)
    - [`minify: true`](/vbilopav/vb-spa/wiki/13.-Configuration-for-application-directories#minify-true)
    - [`minifyInlineHtml: true`](/vbilopav/vb-spa/wiki/13.-Configuration-for-application-directories#minifyinlinehtml-true)
    - [`minifyEngine: "..."`](/vbilopav/vb-spa/wiki/13.-Configuration-for-application-directories#minifyengine-)
    - [`module: "..."`](/vbilopav/vb-spa/wiki/13.-Configuration-for-application-directories#module-)
- [Configuration for `css` directory files](/vbilopav/vb-spa/wiki/13.-Configuration-for-application-directories#configuration-for-css-directory-files)
     - [`minify: true`](/vbilopav/vb-spa/wiki/13.-Configuration-for-application-directories#minify-true-1)
- [Configuration of `libs` directory files](/vbilopav/vb-spa/wiki/13.-Configuration-for-application-directories#configuration-of-libs-directory-files)
     - [`minify: true`](/vbilopav/vb-spa/wiki/13.-Configuration-for-application-directories#minify-true-2)
     - [`minifyEngine: "..."`](/vbilopav/vb-spa/wiki/13.-Configuration-for-application-directories#minifyengine--1)
     - [`module: "..."`](/vbilopav/vb-spa/wiki/13.-Configuration-for-application-directories#module--1)

***

[14. Bundle configurations and fine tuning](/vbilopav/vb-spa/wiki/14.-Bundle-configurations-and-fine-tuning)
- [Intro](/vbilopav/vb-spa/wiki/14.-Bundle-configurations-and-fine-tuning#intro)
- [How that works?](/vbilopav/vb-spa/wiki/14.-Bundle-configurations-and-fine-tuning#how-that-works)
- [Fine tuning](/vbilopav/vb-spa/wiki/14.-Bundle-configurations-and-fine-tuning#fine-tuning)