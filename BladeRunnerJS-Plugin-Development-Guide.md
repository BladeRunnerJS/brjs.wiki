BladeRunnerJS supports the following plug-in interfaces:

* `ModelObserverPlugin`
* `CommandPlugin`
* `ContentPlugin` & `BundlerContentPlugin`
* `TagHandlerPlugin` & `BundlerTagHandlerPlugin`
* `AssetPlugin` & `AssetLocationPlugin`
* `MinifierPlugin`
* `TestPlugin` (_not yet available_)
* `BundleFilterPlugin` (_not yet available_)

## Browser Plug-in Lifecycle

[DIAGRAM]

## Accessing Plug-ins Via The Model

Plug-ins can be accessed directly via `BRJS.plugins()`, or indirectly using one of the many methods that makes use of plug-ins under the convers, for example:

* `BRJS.runCommand(String... args)`
* `BundlableNode.getSourceModule(String requirePath)`
* `BundlableNode.getBundleSet()`

## Bundler Plug-in Relationships

Often you will write plug-ins that implement only a single plug-in interface, but bundler plug-ins often involve a number of plug-ins, due to the following inter-dependencies that they have:

* The `AssetLocationPlugin` recognizes JavaScript locations by virtue of there being either a manifest-file or a recognizer-file.
* The `AssetPlugin` will only 'recognize' js source files within supported asset locations (using `getJsStyle()`), so is dependent on an `AssetLocationPlugin`.
* The `BundlerContentPlugin` will only serve assets it recognizes (unless it's a composite), so we need a corresponding `AssetPlugin`.
* The `BundlerTagHandlerPlugin` plug-in will only generate requests for `BundlerContentPlugin` instances it's associated with (unless it's a composite).


## Target Plug-ins for 1.0

Here are some of the more interesting plug-ins that will be available with the 1.0 release:

* BladeRunnerJS Thirdparty Library Support (`AssetLocationPlugin`, `AssetPlugin`, `BundlerContentPlugin` & `BundlerTagHandlerPlugin`)
* Node.js Thirdparty Library Support (`AssetLocationPlugin`, `AssetPlugin`, `BundlerContentPlugin` & `BundlerTagHandlerPlugin`)
* BladeRunnerJS Conformant Library Support (`AssetLocationPlugin` -- class support is dependent on other plug-in)
* Node.js style class support (`AssetPlugin`, `BundlerContentPlugin` & `BundlerTagHandlerPlugin`)
* Namespaced style class support (`AssetPlugin`, `BundlerContentPlugin` & `BundlerTagHandlerPlugin`)
* Closure Compiler minification with single-level source map support (`MinifierPlugin`)
* HTML template bundling (`BundlerContentPlugin` & `AssetPlugin`)
* XML config bundling (`BundlerContentPlugin` & `AssetPlugin`)
* I18N internatiionalization support (`BundlerTagHandlerPlugin`, `BundlerContentPlugin` & `AssetPlugin`)
* Aliasing IoC mechanism (`BundlerContentPlugin`)
* Js-test-driver test runner for fast browser-based testing (`TestPlugin`)
* Selenium test runner for pointy-clicky browser-based tests (`TestPlugin`)
* In-built Jetty web server (`CommandPlugin`)
* Flat-file export support (`CommandPlugin`)
* WAR export support (`CommandPlugin`)
* Templated project and blade creation (`CommandPlugin`)

## Most Wanted List

These are plug-ins we're not planning to write for 1.0, but which we believe our plug-in interfaces are capable of supporting, and for which we'd love to see contributions:

* EcmaScript6 support so we can write standards based code now (`AssetPlugin`, `BundlerContentPlugin` & `BundlerTagHandlerPlugin` -- depends on the BRJS conformant library plug-in)
* TypeScript for strongly typed JavaScript, including sourcemap support (`AssetPlugin`, `BundlerContentPlugin` & `BundlerTagHandlerPlugin` -- depends on the BRJS conformant library plug-in)
* Bower style library support (`AssetLocationPlugin`, `AssetPlugin`, `BundlerContentPlugin` & `BundlerTagHandlerPlugin`)
* Bower package management support (`CommandPlugin`)
* JsHint to provide JavaScript linting support (`BundleFilterPlugin`)
* LessCSS to allow leaner style-sheets (`AssetPlugin`, `BundlerContentPlugin` & `BundlerTagHandlerPlugin`)
* UglifyJS version 2 minification, with multi-level source map support (`MinifierPlugin`)
* Karma test runner for reliable browser based testing (`TestPlugin`)
* Node.js test runner for reliable non-browser based testing (`TestPlugin`)
* App-Cache support as an alternative to HTTP caching (`ContentPlugin`)
* Heroku deployment support (`CommandPlugin`)

We'll provide quick responsive support for anybody attempting to write any of these plug-ins that runs into problems in the core code base.

## Plug-in Interfaces

The plug-in interfaces are defined as follows:

[[uml/plugin-interfaces.png]]


## Plug-in Registration

Plug-ins are registered using the [SPI Mechanism](http://docs.oracle.com/javase/tutorial/sound/SPI-intro.html) introduced in Java 6. All plug-ins available on the class-path will be automatically discovered, and be usable from within BladeRunnerJS. At present this can only be done by dropping plug-ins into the 'conf/java' directory, but by 1.0 we'll support plug-ins that get pulled in much the same way as libraries can, with the potential to do this using a package management tool like Bower.


## Circular Dependencies

Because plug-ins form part of the model, yet use the model to initialize themselves, an untenable circular dependency exists. To overcome this problem, each concrete plugin instance is wrapped inside a [Virtual Proxy](http://en.wikipedia.org/wiki/Lazy_loading#Virtual_proxy) that delays plug-in initialization until somebody attempts to actually use the plug-in.

Since code interested in interacting with a subset of the plug-ins will often need to query all of them to locate the ones it needs, certain _identifier_ methods are proxied through before the object's `setBRJS()` method has been invoked, which plug-in authors must be aware of. Another consequence of wrapping all plug-ins in a virtual proxy is that the `instanceof` operator and the `getClass()` method does not work as expected. The `Plugin.instanceOf()` and `Plugin.getPluginClass()` methods are provided to overcome these deficiencies (see [BRJS Initialization Problem](https://github.com/BladeRunnerJS/brjs/wiki/BRJS-Initialization-Problem) for more details).

## Further Reading

* [Model And Plugin Design](https://github.com/BladeRunnerJS/brjs/wiki/Model-And-Plugin-Design)
* [NodeObserver Design](https://github.com/BladeRunnerJS/brjs/wiki/NodeObserver-Design)
* [BRJS Initialization Problem](https://github.com/BladeRunnerJS/brjs/wiki/BRJS-Initialization-Problem)
* [Bundler Source Map Support](https://github.com/BladeRunnerJS/brjs/wiki/Bundler-Source-Map-Support)
