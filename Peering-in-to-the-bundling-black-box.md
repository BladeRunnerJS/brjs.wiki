One of the complaints with the original bundling code was that it provided very little information as to why it had made the decisions it did, making debugging difficult. To overcome this in the new code-base, we will offer better logging and an improved dependencies command.

# Bundler Logging

Given a default aspect, with an 'index.html' page, and an xml config file ('config.xml'), both pointing to 'Class1.js', which itself points to 'Class2.js', we should get the following log output:

	Handling logical request '/js/js.bundle' for app 'app1'.
	Aspect 'default' identified as context for request '/js/js.bundle'.
	Bundler 'JsCompositeBundler' identified as handler for request '/js/js.bundle'.
	Aspect 'default' contains seed files 'index.html', 'resources/xml/config.xml'.
	App 'app1' has source locations 'aspect-default/src', 'lib/lib1', 'bladeset-default/blades/blade-b1/src'.
	File 'index.html' depends on 'novox/Class1.js'.
	File 'resources/xml/config.xml' has no dependencies.
	File 'novox/Class1.js' depends on 'novox/Class2.js'.
	File 'novox/Class2.js' has no dependencies.

Notice how all paths are relative to the aspect, so they are easier to read.

# Dependencies Command

In addition to the improved logging, some dependencies commands should be offered:

* `aspect-deps <app> [<aspect>]`
* `workbench-deps <app> <bladeset> <blade>`
* `dep-insight <app> <require-path> [<aspect>]`
* `dep-alias-insight <app> <require-path> [<aspect>]`

These should probably be modelled after gradle's `dependencies` and `dependencyInsight` commands, and provide output like this:

	Aspect 'default' dependencies found:
	    +--- 'index.html' (seed file)
	    |    \--- 'novox/Class1'
	    |    |    +--- 'novox/Class2'
	    +--- 'resources/xml/config.xml' (seed file)
	    |    \--- 'novox/Class1' (*)

	    (*) - dependencies omitted (listed previously)

and this:

	Source module 'novox/Class1' dependencies found:
	    +--- 'novox/Class2'
	    |    \--- 'index.html'

and finally this:

	Alias 'br.foo.the-alias' composition:
	    name: 'br.foolib.the-alias' (defined in 'br/foolib/resources/aliasDefinitions.xml')
	    interface: 'br.foolib.TheInterface' (defined in 'br/foolib/resources/aliasDefinitions.xml')
	    class: 'acme.MegaClass' (defined in 'helperlib/resources/aliasDefinitions.xml' within group 'helperlib.g1')
	         -- (selected for use within 'default-aspect/resources/aliases.xml')
	
	Alias 'br.foo.the-alias' dependencies found:
	    +--- 'novox/pkg/SomeClass'
	    |    \--- 'novox/pkg/SomeUnusedClass'
	    |    |    \--- 'index.html'