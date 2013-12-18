We need to add support for detecting when an alias is used in a Node.js style class, and this could be done in one of two ways:

1. Scan Node.js style classes with a trie containing all possible aliases.
2. Allow `require()` to be passed alias references.

The former would be more complicated to implement and less performant due to the need to re-scan all Node.js style classes each time any of the aliases files change. The latter also looks better to the eye, and fits in With Adam Iley's vision that `require()` should be used for other things like requiring services and HTML templates.

Vanilla CommonJs supports three types of require path:

* `require('absolute-require-path')`
* `require('./relative-require-path')`
* `require('/file-path')`

So that we can add support for aliases, services and HTML templates, we could introduce new leading characters, for example:

* `require("@the-alias")`
* `require("#the-service")`
* `require("$html-template")`

Or we could adopt the plug-in syntax [RequireJS](http://requirejs.org/) uses, for example:

* `require("alias:the-alias")`
* `require("service:the-service")`
* `require("html:html-template")`
