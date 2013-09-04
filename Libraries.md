Node Style Libraries
--------------------

* directory with an index.js in it.
* directory with a package.json file in it.  The package.json file must have a main attribute pointing to a javascript file.
* npm style: directory with a package.json file, with lots of attributes, including name, version, dependencies, main, etc.

Node libraries are usually installed to a well known location (node_modules) - usually automatically by npm -- and the whole public api is accessed by requiring the module by name:

```javascript
var MyLib = require('MyLib');
```
Caplin Style Libraries
----------------------

* directory with a library.manifest file in it.
* directory with a src directory in it.

Caplin Libraries must currently be installed to the appropriate location (sdk\libs\javascript or sdk\libs\javascript\thirdparty).  The public API consists of classes (somewhat like a java jar), which are referenced through namespaces.

```javascript
var MyClassInMyLib = new caplin.mylib.MyClassInMyLib();
```

BladeRunnerJS Style Libraries
-----------------------------

We want to support both kinds of library - where the public api is provided or where it is a bag of classes that can be used.


