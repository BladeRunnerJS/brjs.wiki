Node Style Libraries
--------------------

* directory with an index.js in it.
* directory with a package.json file in it.  The package.json file must have a main attribute pointing to a javascript file.
* npm style: directory with a package.json file, with lots of attributes, including name, version, dependencies, main, etc.

Most commonly, a node style library will contain a 'lib' folder in which the javascript source will be.

Node libraries are usually installed to a well known location (node_modules) - usually automatically by npm -- and the whole public api is accessed by requiring the module by name:

```javascript
var MyLibAPI = require('MyLib');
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

```javascript
var MyLibAPI = require('MyLib');
var MyClassInMyLib = require('MyLib/MyClass');
```

This is supported by node currently, but requires that the MyClass.js file is at the top level of the folder.  This is ugly and causes a problem for organising test code and other kinds of assets.

The proposal is to add some optional BladeRunnerJS specific options to the package.json file, e.g srcRoot:

```javascript
{
  "name": "MyLib",
  "version": "0.0.1",
  "description": "A library.",
  "main": "./lib/api.js",
  "srcRoot": "./lib"
}
```

If there is a srcRoot, then when you require something inside a library, it will get rewritten.
so just as `require('MyLib')` gives you the result of getting `<libraries location>\MyLib\lib\api.js`, so `require('MyLib\MyClass')` will give you the result of getting `<libraries location>\MyLib\lib\MyClass.js` - the srcRoot has been added into the path.