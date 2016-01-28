## Model

The BRJS model is a hierarchical object model similar to what you find in a browser, where `brjs` is the root node of the model. Some examples of model accessor code are:

  * `brjs.app('my-app').defaultAspect()`
  * `brjs.app('my-app').bladeset('fx').blade('tile').workbench()`

Although the asset containers (e.g. _aspect_ & _blade)_) within the model are discovered by core BRJS code, the assets within these containers are discovered by plug-ins, and are accessed via `AssetContainer.assets()` (e.g. `brjs.app('my-app').defaultAspect().assets()`).

Each part of the object-model contains methods for accessing the resources that that object logically contains (e.g. _blade-sets_ contain _blades_, and _blades_ contain _workbenches_, and _workbenches_ contain _tests_, etc).

## Memoization / File-Watching

Because we use an object model that can be queried at will, rather than an imperative style of coding where we can order operations so that expensive operations are performed only once, memoization must be used to make the performance acceptable. This is done by having accessor methods make use of a memoization primitive (`MemoizedValue`) to ensure that work is only re-performed when there have been changes to relevant parts of the disk.

Consider the following code for example:

~~~js
private File dir; // initialized somehow
private MemoizedValue<Workbench> memoizedWorkbench = new MemoizedValue(dir);

public Workbench workbench() {
  return memoizedWorkbench.value(() -> {
    return new Workbench(this, new File(dir, "workbench"));
  });
}
~~~

Here, the Java 8 lambda contains the code that will perform the actual work, but this won't be re-run until a file change is detected within `dir`. This is very cheap to do because the file watching happens in a background thread, and `MemoizedValue.value` need only check a boolean value to determine whether it can return the memoized value, or whether it should rebuild a new one.

In practice, you won't see as much memoization code as you might naturally expect to since we have `NodeItem` and `NodeList` classes that wrap `MemoizedValue`, and which are used to for single object and object list accessor methods respectively. `NodeItem` and `NodeList` also prevent objects being re-created too, which wouldn't be the case if the simpler `MemoizedValue` primitive was used. Unfortunately, these classes obfuscate what's actually happening for little benefit, and if they hadn't pre-dated the creation of `MemoizedValue` probably wouldn't exist.

## Model Instantiation

The model is instantiated fresh each time the `brjs` command is run. This is done by the `CommandRunner` class, and must be done before the `CommandPlugin` instances (which provide the various sub-commands) can be interacted with, since these command plug-ins are given a reference to the model at initialization, within `setBRJS()`.

Additionally, model instantiation is also sometimes initiated by `BRJSDevServlet`, since it's possible to use the BRJS servlet (the workhorse behind `brjs serve`) in a Java App server of your choice, allowing the development environment to be more representative of the production environment.

Because the BRJS model isn't thread-safe, but Java Servlets are required to be thread-safe, model initialization and model acquisition are performed using `ThreadSafeStaticBRJSAccessor`, using its `initializeModel()` and `aquireModel()` methods.

## Asset Discovery

Some parts of the model are discovered using plug-ins rather than by the core BRJS code. To understand this better, consider this diagram which shows some of the parts of the model that are discovered by core code:

![BRJS Image Model](https://raw.githubusercontent.com/wiki/BladeRunnerJS/brjs/img/brjs-intro/brjs-object-model.png)

Some things to note here:

  1. Each box in this diagram is a node in the object model, and as such implements `Node`.
  2. The yellow nodes are able to contain JavaScript and non-JavaScript assets, and implement `AssetContainer`.
  3. Nodes with red text are able to have bundles generated for them, and implement `BundlableNode`.
  4. Nodes with underlined red text have index pages that can be served to the browser, and implement `BrowsableNode`.

The JavaScript and non-JavaScript assets within each _asset-container_ can be accessed using the `AssetContainer.assets()` method, but the asset containers use the registered `AssetPlugin` instances to actually find these assets. The `AssetPlugin` interface has a single `discoverFurtherAssets()` method that allows each asset plug-in the chance to discover leaf node assets within a directory (using the `registerAsset()` call-back), or completely new directories to discover assets within (using the `discoverFurtherAssets()` call-back).

When an asset plug-in invokes the `discoverFurtherAssets()` call-back, this in turn causes `discoverFurtherAssets()` to be invoked on each asset plug-in for this newly discovered directory. In this way, the various asset plug-ins are able to work together in concert to discover the complete set of assets available within each asset container. At present, asset plug-ins that discover leaf nodes are distinct from asset plug-ins that discover directory structures, but this isn't required.

Because the original BladeRunner had some complex rules for how how JavaScript modules implicitly depend on any resources within the same directory and any parent directories, or the asset-container `resources` directory, and since thirdparty global libraries and NPM libraries require different rules again, the plug-ins take advantage of the modelling power of the asset-graph to create assets that don't tie to any asset files (like directory assets), but which allow plug-ins to ensure that any implicit asset dependencies will be correctly represented.

## Bundle Set Creation

The bundle-set is the collection of assets (JavaScript and non JavaScript files) that are reachable in the asset-graph from a set of seed assets. These seed assets are determined by starting with the seed assets for the aspect, workbench, test, or whatever you need a bundle for, and by walking the asset-graph until we find everything.

The bundle set is created using `BundlableNode.getBundleSet()`, which in turn uses `BundleSetCreator.createBundleSet()` to do the work.

TODO: more to come...

## Bundling

TODO...

## Server

Notes:

~~~
BRJSDevServlet.init():
  ThreadSafeStaticBRJSAccessor.initializeModel
  BRJS brjs = ThreadSafeStaticBRJSAccessor.aquireModel()
  App app = BRJSServletUtils.localeAppForContext(brjs, servletContext)

BRJSDevServlet.doGet()
  app.requestHandler().handleLogicalRequest()


ContentPlugin.getRequestPrefix()
~~~

## Tries

TODO...
