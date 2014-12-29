## The `OrderedPlugin` interface

This is not a _final_ plug-in interface itself, but is extended by some of the other plug-in interfaces where plug-in ordering is important. It seems like a sensible design since it allows plug-ins to fully describe their ordering requirements in terms of other plug-ins they are aware of.


## The `CommandPlugin` interface

This is a good, solid interface. There have been some objections as to the way in which we make argument parsing available though:

  1. It requires that `ArgsParsingCommandPlugin` is extended, yet this may not be immediately obvious to people, or may feel like something that isn't properly supported.
  2. It requires developers to use the [JSAP](http://www.martiansoftware.com/jsap/) library, which is poorly documented and doesn't have a fluent interface, even though that would feel more natural.

At a minimum, it would make sense to make a very big mention of `ArgsParsingCommandPlugin` in the `CommandPlugin` docs, and to provide examples of the three types of argument you can document with JSAP, to make up for it's documentation. It might also make sense to rename `ArgsParsingCommandPlugin` to `JSAPPlugin` or `JSAPArgsParsingCommandPlugin`, to make it more obvious that it's reliant on a particular library.


## The `ModelObserverPlugin` interface

This interface has no methods other than those defined within `Plugin`, and is merely used as a marker, to denote intent. There is therefore no more to say about it.


## The `TagHandlerPlugin` interface

This interface mostly makes sense. The `getDependentContentPluginRequestPrefixes()` seems awkward though, particularly since there is already a `getGeneratedContentPaths()` method, so it would be good to see whether this can either be removed, renamed or merged with the other method. Another potential concern is that tag-handlers are presently only able to handle tags with attributes, and can't handle tags withs inner tags. This might easilly become a problem later, and could be solved by passing the tag text in the interface, but by providing a utility to convert to a map of attributes.


## The `ContentPlugin` interface

This interface has a couple of dubious methods:

  * `getCompositeGroupName()`, since it doesn't make sense for the fact that some content plug-ins use composition to need to be exposed though the interface.
  * `getContentPathParser()`, since although this allows plug-ins to depend on other plug-ins in a less brittle way, it potentially reduces the longevity of the interface if there are some future content plug-in are discovered that can't parse their arguments using `ContentPathParser`.

It probably makes sense to get rid of `getCompositeGroupName()` altogether, and to make `getContentPathParser()` an optional method for plug-ins that choose to implement a new `RoutableContentPlugin` interface.


## The `MinifierPlugin` interface

This interface is almost certainly incorrect, but can't be fixed until we try to add source-map support to BladeRunnerJS. Since that isn't an immediate concern for us, the interface should probably be marked as _beta_ or _unstable_ so that we can feel free to change it later, post 1.0.


## The `AssetPlugin`, `AssetLocationPlugin` & `RequirePlugin` interfaces

This `AssetPlugin` interface is very simple, and would make perfect sense if it didn't try to insist that there should be a one-to-one correspondence between asset-files and assets. `AssetLocationPlugin` on the other hand makes almost no sense, nor does it's sibling interface, `AssetLocation`. The number of awkward method on this interface necesarry so that it can appear that polymorphism is working correctly are strong clues that something is amiss.

As it transpires, the `RequirePlugin` interface is only necesarry because `AssetPlugin` & `AssetLocationPlugin` are broken.

### A Better `AssetPlugin`

The model currently makes available implementations of `AssetContainer` for the things it knows about, and while the `AssetContainer` interface is ever so slightly akward, it's good enough, and provides a solid enough scaffolding for asset discovery to then take place. The `AssetLocation` interface however is flawed, and a broken abstraction, since it means subtly different things to different plug-ins.

Instead, given that asset-locations can be modelled as source modules, it makes more sense to model everything with the _asset-graph_ building blocks we already have:

  * `Asset`
  * `LinkedAsset`
  * `SourceModule`

For this to work, we need _asset-discovery_ to become an iterative process that can be directed by asset plug-ins that have already _recognized_ some top-level or higher-level structures; the logical _asset-locations_ in effect. This iterative asset-discovery mechanism will remove the need for the old `AssetLocationPlugin` and `RequirePlugin` interfaces.

Here's what the new `AssetPlugin` interface might look like:

```js
discoverAssets(AssetContainer assetContainer, MemoizedFile dir, String requirePrefix, List<Asset> implicitDependencies);
```

The first asset plug-in that provides a response when `dir` is the root _asset-container_ directory will be the _root_ asset plug-in for that container, and will be relied upon to allow further _asset-discovery_ to take place in locations the root plug-in identifies.

A helper utility will be made available that invokes the `discoverAssets()` methods on the individual plug-ins, for example:

```js
AssetLocator.discoverAssets(AssetContainer assetContainer, MemoizedFile dir, String requirePrefix, List<Asset> implicitDependencies);
```

By having a `requirePrefix` parameter, the parent asset plug-in can control the structure of the discovered assets. By having an `implicitDependencies` parameter, the parent asset plug-in can force assets to depend on logical _asset-locations_, when that makes sense.