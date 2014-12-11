## Introduction

We'd like BladeRunnerJS developers to be able to make use of the huge number of libraries in NPM, and even to be able to create any pure JavaScript libraries as NPM modules themselves. BladeRunnerJS doesn't currently have a hard dependency on Node.js, and last time we canvassed our user-base some of them were unable to use Node.js even in development, but this may very well have changed in the intervening period. Clearly though, not needing to have this dependency would be even easier from a bureaucratic point of view, whereas integration with NPM is becoming a necessity.

## Integrating NPM

Whereas libraries can currently reside within the application or the SDK (where application libraries take preference over SDK libraries), we'd additionally like NPM modules within an application's `npm_modules` directory to take preference over both of these existing library locations.

Although we originally imagined that we'd also be able to have NPM style libraries within the SDK, and as top level libraries within the application, it's become clear that this approach won't be possible since NPM's installation algorithm can only function correctly when it's able to interpret the _semver_ information for all dependencies.

Therefore, although BRJS libraries will be able to depend on NPM modules, NPM modules will not be able to depend on BRJS libraries. Additionally, if we decide to make use of NPM internally within BRJS or derived products, then we must be prepared to make these modules available publicly, either via NPM itself, or using a private NPM repository like [npm Enterprise](https://www.npmjs.com/enterprise).

### Conundrums

These thoughts lead us to discovering the following conundrums:

  1. If we were willing to place SDK level NPM modules into `BRJS_ROOT/node_modules` rather than `BRJS_ROOT/sdk/libs/node_modules`, then it would be possible to ship with NPM libraries, yet still have NPM correctly handle version dependencies. This would clearly break our rule that everything except `BRJS_ROOT/sdk` can be modified, and we'd also need to ensure that such libraries weren't also provided in the old way, since otherwise we'd end up with multiple plug-ins claiming to be able to offer the same require-paths.
  2. Asset location plug-ins are currently only able to create libraries for directories at known locations, whereas we'd need to be able create them at arbitrary locations.
  3. NPMs ability to allow multiple versions of the same library breaks our plug-in APIs, since it makes it possible for there to be multiple libraries that can provide the same require-paths.


## Depending on Node.js

The `npm install` and `npm update` commands, responsible for populating the `node_modules` directory, contain all the smarts for determining which versions of each module is to be used, potentially allowing us to avoid having a hard dependency on Node.js if we are willing to parse `node_modules`.

On the other hand, not having to re-implement the functionality present within [`require.resolve()`](http://nodejs.org/api/globals.html#globals_require_resolve) or [browserify](http://browserify.org/) would clearly be beneficial if we are able to depend on Node.js. Furthermore, the fact that [browser-modules](https://github.com/BladeRunnerJS/browser-modules) is currently incapable of handling nested dependencies in the way that [browserify](http://browserify.org/) does (e.g. internal source files within a module, or different versions of a library module than what's used elsewhere), makes the use of browserify even more advantageous, assuming it can be used. This is especially true since browser-modules has a different concept of what relative require-paths are for, using them for requiring modules using relative paths, rather than for requiring source files internal to a module.


## Using Browserify

Given that BRJS / NPM inter-dependencies will not be supported, it becomes possible to use browserify to generate a single bundle containing all dependencies need from the `npm_modules` directory. In theory, the following considerations would need to be adhered to to allow browserify to be made compatible with browser-modules:

  1. The browserify module would need to be written before the third-party libraries, so that it's version of require was subsequently replaced by browser-modules.
  2. browser-modules would need to take a reference to the browserify version of `require`, and use it as a back-up when it was unable to handle a query.

Given that the NPM plug-in will need to answer queries about each NPM module in isolation, the following flags should also prove useful:

  * `--no-bundle-external` (allows a single module to be exported or considered in isolation).
  * `--require` (allows a logical module name to be exported, so we don't need to know the `main` script for a module).
  * `--list` (allows the list of files that would otherwise be bundled to be determined).
  * `--deps` (allows the JSON dependency graph of files that would otherwise be bundled to be determined).

Obviously though, we will need a spike to confirm that this approach can be made to work in practice.
