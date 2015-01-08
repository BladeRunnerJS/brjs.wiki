## Technologies we should be using now


### Node.Js

Unlike web browsers, [Node.Js](http://nodejs.org/) is designed for unattended operation, so it's faster and more reliable to run tests directly within Node.Js, though this is only possible for pure JavaScript libraries. Node.js is also good because it allows the developer tooling to be written in JavaScript, which makes sense since the libraries underlying developer tooling can then be made to run on the browser too, which provides all sorts of flexibility.


### NPM + Browserify

[NPM](https://www.npmjs.com/) is even more important than Node.Js, since it harbours by far the largest set of re-usable JavaScript libraries and tooling. It's good because it allows web developers to practice the UNIX philosophy (modularity, clarity, composition, separation, etc) while also solving the _dependency-hell_ problem that plagues most other package managers.

A side effect of using NPM is that allows other tools to work better; for example, [Flow](https://github.com/facebook/flow) can performantly analyze large code bases by only re-analyzing modules that have changed, and [node-resolver for Atom](https://github.com/hughsk/atom-node-resolver) plug-in can follow `require()` statements.

We'd likely need to use browserify to be able to integrate NPM with BladeRunnerJS.


## 6To5

[6To5](https://github.com/6to5/6to5) is a transpiler that creates readable ES5 code, that supports all of ES6's features, that's very well tested so you won't waste time trying to figure out what's happening, and that doesn't require runtime dependencies for the ES5 it generates. There is a browserify plug-in called [6to5-browserify](https://www.npmjs.com/package/6to5-browserify) that allows 6to5 code to be transpiled while exporting for use within a browser.

It may not make sense to make use of ES6 features that aren't natively supported in Node.Js 0.11 for pure JavaScript libraries where the tests are run using Node.Js rather than Karma.


## Flow

[Facebook Flow](https://github.com/facebook/flow) allows performant strong typing of idiomatic JavaScript by using a powerful type inference engine. It can be run iteratively within IDEs for very little cost due to the fact that it only re-analyses NPM modules that have changed.


## ESLint

[ESLint](http://eslint.org/) is a modern JavaScript linter. Linting is something we should be doing, and can start doing for libraries that are converted to NPM.


## Mocha + Chai

[Mocha](http://mochajs.org/) + [Chai](http://chaijs.com/) are more able replacements for [Jasmine](http://jasmine.github.io/).


## Karma

[Karma](http://karma-runner.github.io/) makes it possible to reliably and performantly run unit tests within real browsers.


## React

[React](http://facebook.github.io/react/) is interesting because it betters the MV* frameworks by being much simpler to reason about (due to having one-way bindings), by having [much better performance](http://www.webpagetest.org/video/compare.php?tests=141120_RG_14H8,141120_A7_14H9,141120_VR_14HA,141120_76_14HB,141120_4B_14HC,141120_6E_14HD,141120_RX_14HE,141120_NF_14HF,141120_WZ_14HG), and by using a virtual DOM so that tests can be run in Node.Js rather than a browser.

React is worth committing to as it will continue to be popular even if web components become completely dominant (it will continue to be useful for developing complex web components) but will just as likely be the way people develop applications even after web components come along, in the case where they are mainly used for things like Google Maps integration, etc.


### Less or Sass

Since CSS will continue to be an asset managed by BRJS, and can not be handled separately within new NPM libraries, any CSS processor will need to be integrated with BRJS. The two strongest contenders are:

  * [Less](http://lesscss.org/), as it can be run in Rhino so it works for everyone, but will work much faster if Node.Js is installed and we can use that.
  * [Sass](http://sass-lang.com/), since it has a C++ port called [LibSass](http://libsass.org/) that is finally [reaching](https://github.com/sass/libsass/releases) [parity](https://github.com/sass/libsass/wiki/The-LibSass-Compatibility-Plan) with the Ruby version.

Here are some performance benchmarks for processing a 200K CSS file with these pre-processors:

  * LibSass (0.2s)
  * Less in Node.Js (0.5s)
  * Less in Rhino (~1.5s)

Both of these libraries _could_ meet our needs, but the _unified-theming_ initiative within CaplinTrader should help identify if either of these is strongly preferable.


## Technologies we should be using in the future

### ES6 Modules

Apart from being the module syntax of the future, the ES6 Module Loader API is useful because it provides [five extension hooks](https://github.com/ModuleLoader/es6-module-loader/wiki/Extending-the-ES6-Loader) that allow complete flexibility as to how code and assets depend on each other.

It probably doesn't make sense to start making use of ES6 modules until they are natively supported in Node.Js, Chrome & Firefox, and until browserify+6to5 supports them.


### SystemJS

[SystemJS](https://github.com/systemjs/systemjs) is interesting because it provides the ES6 module loader hooks to support ES6, AMD, CommonJS and global modules all at the same time, including having circular dependencies between such modules. This is particularly interesting because if our libraries and blades could be made to implicitly or explicitly require all of the assets they depended on, then it would be conceivable to have BladeRunnerJS code pulled in via the ES6 module loader in development, and bundled by any ES6 compatible bundlers for production.

SystemJS can't be used until we are are also ready to start making use of ES6 Modules.


### Web Components

Web Components solve many of the problems that BladeRunnerJS exists to solve, and are therefore very important since BRJS really becomes a stop-gap until Web Components are available.

Web Components should be avoided completely until we can be sure the level of browser support they will be given, and then should be avoided until it becomes possible to natively run web components on the browsers we need to support.


### HTTP/2 / SPDY

This is [now supported in all evergreen browsers](http://caniuse.com/#feat=spdy). It removes the need for bundling in the first, and provides better more fine grained caching.


## Technologies we might want to use in the future


## Polymer

[Polymer](https://www.polymer-project.org/) is interesting as it makes web components much easier to write, and given that it includes the 'vulcanize' tool to help with deployment on browsers that don't support HTTP/2.


### jspm.io

[jspm.io](http://jspm.io/) is interesting because it is a package repository of mixed asset libraries that can depend on other ES6, CommonJS or AMD modules originating from NPM, GitHub or Git. Since it's quite likely that NPM won't support mixed asset libraries even after they add support for ES6 modules, jspm.io may continue to be an important repository in the future.


### HTML Exports

[HTML Exports](https://github.com/nevir/html-exports) puts HTML Imports onto a more level playing ground with ES6 Modules.
