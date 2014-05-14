# Introduction to Bundling in BladeRunnerJS

## Why we bundle assets of a similar type together

Traditional monolithic applications typically organize the assets that form the app (e.g. HTML templates, CSS stylesheets, etc) into horizontal seams of the same _asset-type_, so that the app can be efficiently deployed to the browser. Conversely, BladeRunnerJS apps organize their assets into a set of vertical feature-based slices, that we call _blades_. This way of organizing code makes adding and removing business features, and testing business features in isolation much easier.

The problem with splitting your app into vertical, feature-based slices is that, for efficiency reasons, the application must be re-composed into horizontal technology-based seams before it can be deployed to the browser. And, since having a production environment that is subtly different to your development environment is detrimental to productivity, this bundling activity must occur on-the-fly, every time the page is refreshed.

This is what BladeRunnerJS does; it allows you to compose your application as a set of feature _blades_, while deploying your application as a set of _bundles_ of the same _asset-type_.


## When we bundle assets

There are a number of scenarios in which it is necessary to deploy a set of bundles to the browser. In each of these scenarios, what is actually sent to the browser will vary; for example, we don't bundle workbench components or test code in the production application. These scenarios are as follows:

  * Aspect Page (so that app can be viewed in a browser)
  * Blade Workbench Page (so that a blade can be interacted with in isolation)
  * Aspect Test (so that code used by the aspect can be tested)
  * Blade Test (so that a single blade can be tested in isolation)
  * Bladeset Test (so that common code used by multiple blades can be tested)
  * Library Test (so that a re-usable library can be tested)
  * Blade Workbench Test (so that any workbench widgets can be tested)


## What assets actually are

_Assets_ are the generic word we use to describe all of the different types of content that can comprise an application. This includes:

  * JavaScript Source
  * HTML Templates
  * CSS Stylesheets
  * CSS Resources (e.g. Images, Typefaces, etc)
  * I18N Properties Files
  * XML Configuration

_Assets_ that contain references to other _assets_ that should also be bundled are known as _linked-assets_, and in BladeRunnerJS these include the following asset types:

  * JavaScript Source
  * HTML Templates
  * XML Configuration

JavaScript Source is a special type of _linked-asset_ known as a _source-module_. _Source-Modules_ are addressable using a require path, and usually relate to a single JavaScript file on disk, but a single _source-module_ may also be composed from multiple JavaScript files too.


## Asset Containers & Asset Locations

_Asset-Containers_ represent the broad areas on disk where _assets_ can be found by the model. The following are all _asset-containers_:

  * Aspect
  * Bladeset
  * Blade
  * Workbench
  * Test Pack
  * Library

_Asset-Locations_ on the other hand represent the exact directories within an _asset-container_ where _assets_ can be found. The following are all _asset-locations_ for example:

  * `resources`
  * `src`
  * `src-test`

Whereas the discovery of the available _asset-containers_ is a model concern, the discovery of the _asset-locations_ within each _asset-container_ is a plug-in concern (the `AssetLocationPlugin` in this case).

Some _asset-containers_ are _bundlable_, since there is a corresponding scenario for which it is useful to create a _bundle_ for them (see 'When we bundle assets'). Such _bundlable_ _asset-containers_ provide a list of the related _asset-containers_ that should also be included when a _bundle_ is to be generated.


## How assets are bundled together

The bundling process starts by determining a list of _seed_ _linked-assets_ for the _bundlable_ _asset-container_ in question, and adding these to the backlog of _linked-assets_ that need to be processed. One _linked-asset_ from the backlog is processed at a time, as follows:

  * Any _source-modules_ referred to by the _linked-asset_ are added to the backlog (remembering that _source-modules_ are by definition _linked-assets_).
  * The _asset-location_ within which the _source-module_ resides, and any dependent _asset-locations_ of that _asset-location_, are scanned for more _linked-assets_ to be added to the backlog.
  * Only _source-modules_, _linked-assets_ and _asset-locations_ that have never been processed before are re-processed, so that each is only processed once, and so that processing does not continue indefinitely.
  * _linked-assets_ that contain references to _aliases_ are processed in much the same way as if they had direct _source-module_ references, except that the _alias_ is swapped for the concrete _source-module_ it points as part of the bundling process.
  * Once the backlog is empty, the final _bundle-set_ has effectively been generated, containing the list of all _source-modules_, _aliases_ and _asset-locations_ that could potentially be bundled.
  * Exactly which bits of the _bundle-set_ will actually be sent to the client depends on the tags used within the index page, and whether the `HTMLResourceService` and `XMLResourceService` classes are used within the application.
