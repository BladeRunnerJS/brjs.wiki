## Introduction

We'd like BladeRunnerJS developers to be able to make use of the huge number of libraries in NPM, and even to be able to create any pure JavaScript libraries as NPM modules themselves. BladeRunnerJS doesn't currently have a hard dependency on Node.js, and last time we canvassed our user-base some of them were unable to use Node.js even in development, but this may very well have changed in the intervening period. Clearly though, not needing to have this dependency would be even easier from a bureaucratic point of view, yet integration with NPM is becoming a necessity.

## Integrating NPM

Whereas libraries can currently reside within the application or the SDK, where application libraries take precedence over SDK libraries, we'd additionally like NPM modules within an application's `node_modules` directory to take precedence over both of these locations.

It should also be possible to distribute SDK libraries as NPM modules, and to develop NPM library modules at the application level, using NPM's [local-paths](https://docs.npmjs.com/files/package.json#local-paths) feature. The [global-install](https://github.com/BladeRunnerJS/brjs/issues/1) feature is somewhat incompatible with _local-paths_, but this is because [global-install is a misnomer](https://github.com/BladeRunnerJS/brjs/issues/1#issuecomment-66971922).

Although we originally imagined that we'd be able to have a mix and match approach, where libraries of all types can co-depend on each other, it's become clear that this approach won't be possible since NPM's installation algorithm can only function correctly when it's able to interpret the _semver_ information for all dependencies. Therefore, although BRJS libraries will be able to depend on NPM modules, NPM modules won't be able to depend on BRJS libraries.

Now, it would be possible to create a `brjs.require()` method that allows modules bundled by BRJS to be required, but this would be a bad idea since it would lead to backwards compatibility issues every time a library was migrated to NPM.

Instead, if `brjs.require()` allowed assets available using the plug-in syntax to be resolved (e.g. HTML templates, I18N tokens & services, etc), then it would become possible to develop multi-asset libraries within NPM in a safe way, since multi-asset resources will never be made available natively within NPM. It's also possible that [6to5ify](https://github.com/6to5/6to5ify) could allow the standard ES6 import syntax to be used to import assets from BRJS using plug-in style require-paths.


## Depending on Node.js

The `npm install` and `npm update` commands, responsible for populating the `node_modules` directory, contain all the smarts for determining which versions of each module is to be used, potentially allowing us to avoid having a hard dependency on Node.js if we are willing to parse `node_modules`.

On the other hand, not having to re-implement the functionality present within [`require.resolve()`](http://nodejs.org/api/globals.html#globals_require_resolve) or [browserify](http://browserify.org/) would clearly be beneficial if we are able to depend on Node.js. Furthermore, the fact that [browser-modules](https://github.com/BladeRunnerJS/browser-modules) is currently incapable of handling nested dependencies in the way that [browserify](http://browserify.org/) does, and the fact that browser-modules has a different notion of what relative require-paths actually do, makes being able to use browserify directly even more beneficial.


## Using Browserify

Given that BRJS / NPM inter-dependencies will not be supported, it becomes possible to use browserify to generate a single bundle containing all dependencies needed from the `node_modules` directory. In theory, the following considerations would need to be adhered to to allow browserify to be made compatible with browser-modules:

  1. The browserify module would need to be emitted before third-party libraries, so that it's version of `require` was ultimately replaced by browser-modules version.
  2. browser-modules would need to take a reference to the browserify version of `require`, and use it as a back-up when it was unable to handle a query.

Given that the NPM plug-in will need to answer queries about each NPM module in isolation, the following flags should also prove useful:

  * `--no-bundle-external` (allows a single module to be exported or considered in isolation).
  * `--require` (allows a logical module name to be exported, so we don't need to know the `main` script for a module).
  * `--list` (allows the list of files that would otherwise be bundled to be determined).
  * `--deps` (allows the JSON dependency graph of files that would otherwise be bundled to be determined).

Obviously though, we will need a spike to confirm that this approach can be made to work in practice.


## Other Issuess

Libraries aren't currently plug-able as the model dictates that libraries are the directories beneath 'BRJS_SDK/sdk/libs/javascript' and 'BRJS_SDK/apps/<app>/libs'. The asset-location plug-ins are then each given a chance to describe the asset locations within a particular library directory (`getAssetLocationDirectories()` and `getSeedAssetLocationDirectories()`), and can also work together with other plug-ins to provide these asset locations (`allowFurtherProcessing()`).
