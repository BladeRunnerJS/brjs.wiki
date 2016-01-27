## Model

The BRJS model is a hierarchical object model similar to what you find in a browser, where `brjs` is the root node of the model. Some examples of model accessor code are:

  * `brjs.app('my-app').defaultAspect()`
  * `brjs.app('my-app').bladeset('fx').blade('tile').workbench()`

Although the asset containers (e.g. _aspect_ & _blade)_) within the model are discovered by core BRJS code, the assets within these containers are discovered by plug-ins, and are accessed via `AssetContainer.assets()` (e.g. `brjs.app('my-app').defaultAspect().assets()`).

Each part of the object-model contains methods for accessing the resources that that object logically contains (e.g. _blade-sets_ contain _blades_, and _blades_ contain _workbenches_, and _workbenches_ contain _tests_, etc).

## Memoization / File-Watching

The accessors methods use a memoization primitive (`MemoizedValue`) to prevent us constantly re-scanning the disk, and re-creating objects each time an accessor method is invoked.

Consider the following code for example:

~~~js
private File dir; // initialized somehow
private MemoizedValue<Workbench> memoizedWorkbench = new MemoizedValue(dir);

public Workbench workbench() {
  return memoizedValue.value(() -> {
    return new Workbench(this, new File(dir, "workbench"));
  });
}
~~~

Here, the Java 8 lambda contains the code that will perform the actual work, but this won't be re-run until a file change is detected within `dir`. This is very cheap to do because all file watching happens on a background thread that updates the boolean `rebuild` flags within the `MemoizedValue` instances, meaning that `MemoizedValue.value` need only check a boolean value to determine whether it can return the memoized value, or whether it should rebuild a new one.

In practice, you won't see as much memoization code as you might naturally expect to since the `NodeList` and `NodeItem` classes wrap `MemoizedValue`. These classes pre-date `MemoizedValue`, and are quite possibly harder to understand than if we'd just used `MemoizedValue` and had a bit more boiler plate.

## Model Instantiation

Model instantiation is typically initiated by the `CommandRunner` class, since the various `CommandPlugin` instances depend on the model. However, model instantiation can also be initiated by `BRJSDevServlet`, since it's possible to use the BRJS servlet (aka the BRJS server) in the Java App server of your choice, allowing the development and production environments to be more representative of each other.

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
