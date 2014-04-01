As of BladeRunnerJS 0.6, it's currently impossible to to have both CommonJs classes that fully utilize NamespacedJs classes, and NamespacedJs classes that fully utilize CommonJs classes. If we order the JavaScript as follows (which we currently do):

  * CommonJs Classes
  * CommonJs Globalization Code
  * NamespacedJs Classes

Then NamespacedJs classes can make full use of CommonJs classes, but CommonJs classes can only make use of, but not extend or implement, NamespacedJs classes. This is because the CommonJs classes get defined within the globalization block, before the NamespacedJs classes have been defined. It is worth also pointing out that, even here, it's only possible for CommonJs classes to _use_ NamespacedJs classes if they delay all `require()` invocations for non static dependencies until the first time a class is constructed. For example:

	var br = require('br/Core');
	var SomeInterface = require('br/SomeInterface');
	var Util;
	
	var MyClass = function() {
		// we don't require non-static dependencies until the first time a class is constructed
		if(!Util) {
			Util = require('br/Util');
		}
	};
	br.implement(MyClass, SomeInterface);
	
	MyClass.prototype.someMethod = function() {
		Util.doStuff();
	};

If we arrange the code like this instead:

  * CommonJs Classes
  * NamespacedJs Classes
  * Globalization of CommonJs Classes

Then the CommonJs classes can theoretically make full use of the NamespacedJs classes, but the NamespacedJs classes can make no use whatsoever of the CommonJs classes, as they have neither been created nor globalized. Ultimately this is because CommonJs is viral, in that it requires all code be converted to CommonJs modules once any CommonJs modules are used.

## Making NamespacedJs classes good CommonJs citizens

A NamespacedJs class that looks like this:

	pkg.MyClass = function() {
		this.logger = new br.Logger();
	};
	br.Core.implement(pkg.myClass, br.SomeInterface);

could be automatically wrapped in a define module, where the transpiled class looked like this:

	namespaced_define('pkg/MyClass', ['br/Core', 'br/SomeInterface'], function(require) {
	pkg.MyClass = function() { require.requireAll(['br/Logger']);
		this.logger = new br.Logger();
	};
	br.Core.implement(pkg.myClass, br.SomeInterface);
	
	return pkg.MyClass;
	};

Here, a special version of the `define()` method, called `namespaced_define()`, is used, which differs from the original `define()` method in the following ways:

  * To reduce the chance of naming clashes with existing code, this method defines a `require` parameter, but not the `modules` or `exports` parameters that `define()` defines, returning the exported class instead.
  * The list of statically required modules are passed to `namespaced_define()` as an argument, where the requiring and globalizing of these modules becomes the responsibility of the method.
  * Non static dependencies are brought in and globalized using an invocation of `require.requireAll()`, where the actual work is only done the very first time this method is invoked.

As was done with CommonJs transpilation, care has been taken to keep the transpiled code looking as similar to the original code as possible, so that developers can debug it without feeling like they are debugging alien code.

## Automatically Determining Static Dependencies

Currently, in BladeRunnerJS 0.6, static dependencies are defined using a hard-coded regular expression that looks for invocations of any of the following methods:

  * `br.Core.extend()`
  * `br.Core.implement()`
  * `caplin.extend()`
  * `caplin.implement()`
  * `caplin.inherit()`

This approach has always been limiting, but has recently become a sticking point given our decision to make 'br/Core' a class, rather than a thirdparty library. Although the thing being extended is brought in as a static dependency, we don't also create a static dependency on 'br/Core' itself, and we certainly don't do this for external classes or modules like 'caplin/extend', etc.

To overcome this problem, we ideally need to be able to detect which dependencies are used statically outside of any of the method blocks, and ideally without the computational expense of using a full parser. One approach to this which should be both performant and reliable would be to create a filter chain like this:

  * `JsCommentStripper` -> `StringStripper` -> `CodeBlockStripper`

While `JsCommentStripper` is a pre-existing class that is already known to be reliable, `StringStripper` and `CodeBlockStripper` would be new classes. The `CodeBlockStripper` would be a very simple class that counts opening and closing curly braces, so it always knows how many levels of indentation it is within, where it only outputs code in the global scope. This naïve implementation can only work reliably if the code it given to process has first been stripped of comments and strings, since these might contain curly braces that shouldn't be counted, hence the need for the `JsCommentStripper` and the `StringStripper`.

To determine the complete list of dependencies we would run the trie over the class after it has been stripped of comments, whereas to determine the list of static dependencies we would run the trie over the class after it has been through the code block stripper.

### Tolerating Static Dependency Errors

Because NamespacedJs classes will continue to access all exported variables globally, rather than using what is returned by `require()`, the `namespaced_define()` method can be designed to be tolerant of circular dependencies, meaning that our filter chain should be adequate rather than using a full parser, even in the face of the occasional mistake.

For example, in this class:

	namespaced_define('pkg/MyClass', ['pkg/Class1'], function(require) {
	pkg.Class2 = function() {
		this.regExp = /[}%£]*/;
		this.obj = new pkg.Class1();
	};
	
	return pkg.MyClass2;
	};

`'pkg/Class1'` has incorrectly been defined as a static dependency because of the curly brace within the literal regular expression. Assuming that `'pkg/Class1'` itself depends on `'pkg/Class2'`, and has caused it to be defined for the first time, then we would end up with a circular dependency when processing the defines.

Whereas the `define()` method should fail-fast if it asked to define a module that is currently in the process of being defined (a catastrophic circular dependency), the `namespaced_define()` method can simply ignore subsequent requests for a module that is still being constructed. In most cases, programs with incorrectly determined static dependencies will still continue to work, and the developer will still get a good error message for cases where a modules that needs to exist has not yet been created.

## Inserting `require.requireAll()`

To be defined...
