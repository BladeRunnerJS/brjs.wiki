## The `OrderedPlugin` interface

This is not a _final_ plug-in interface itself, but is extended by some of the other plug-in interfaces where plug-in ordering is important. It seems like a sensible design since it allows plug-ins to fully describe their ordering requirements in terms of other plug-ins they are aware of.


## The `CommandPlugin` interface

This is a good, solid interface. There have been some objections as to the way in which we make argument parsing available though:

  1. It requires that `ArgsParsingCommandPlugin` is extended, yet this may not be immediately obvious to people, or may feel like something that isn't properly supported.
  2. It requires developers to use the [JSAP](http://www.martiansoftware.com/jsap/) library, which is poorly documented and doesn't have a fluent interface, even though that would feel more natural.

At a minimum, it would make sense to make a very big mention of `ArgsParsingCommandPlugin` in the `CommandPlugin` docs, and to provide examples of the three types of argument you can document with JSAP, to make up for it's documentation. It might also make sense to rename `ArgsParsingCommandPlugin` to `JSAPCommandPlugin` or `JSAPArgsParsingCommandPlugin`, to make it more obvious that it's reliant on a particular library.


## The `ModelObserverPlugin` interface

This interface has no methods other than those defined within `Plugin`, and is merely used as a marker, to denote intent. There is therefore no more to say about it.


## The `TagHandlerPlugin` interface

This interface mostly makes sense. The `getDependentContentPluginRequestPrefixes()` seems awkward though, and as far as I can tell can be determined automatically from `getGeneratedContentPaths()`. Assuming this is the case, this method should be removed, and a utility method provided to calculate it instead, for example:

```
ContentPathPrefixLocator.getDependentContentPluginRequestPrefixes(List<String> contentPaths)
```

Another potential concern is that tag-handlers are presently only able to handle tags with attributes, and can't handle tags containing other tags. This might easily become a problem later, and could be solved by instead passing the tag contents as a string, and providing a utility to convert to a map of attributes where this is sufficient.


## The `ContentPlugin` interface

This interface has a couple of dubious methods:

  * `getCompositeGroupName()` seems wrong since it breaks the _interface-segregation_ principle, given that not all plug-ins are composites.
  * `getContentPathParser()` also seems wrong since it may limit longevity if we discover some future content plug-ins that can't parse their arguments using `ContentPathParser`, and in any case is awkward for plug-ins that don't have any complex parsing to perform.

Two new interfaces could be created (e.g. `CompositeContentPlugin` and `RoutableContentPlugin`) that add these methods in for those that want to implement them.


## The `MinifierPlugin` interface

This interface is almost certainly incorrect, but can't be fixed until we try to add source-map support to BladeRunnerJS. Since that isn't an immediate concern for us, the interface should probably be marked as _beta_ or _unstable_ so that we can feel free to change it later, post 1.0.


## The `AssetPlugin`, `AssetLocationPlugin` & `RequirePlugin` interfaces

This `AssetPlugin` interface is very simple, and would make perfect sense if there really was always a one-to-one correspondence between asset-files and assets. `AssetLocationPlugin` on the other hand makes almost no sense, nor does it's sibling interface, `AssetLocation`. The number of awkward method on this interface necesarry so that it can appear that polymorphism is working correctly are strong clues that something is amiss.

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
discoverAssets(AssetContainer assetContainer, MemoizedFile dir, String requirePrefix,
    List<Asset> implicitDependencies);
```

The first asset plug-in that provides a response when `dir` is the root _asset-container_ directory will be the _root_ asset plug-in for that container, and will be relied upon to allow further _asset-discovery_ to take place in locations the root plug-in identifies.

A helper utility will be made available that invokes the `discoverAssets()` methods on the individual plug-ins, for example:

```js
AssetLocator.discoverAssets(AssetContainer assetContainer, MemoizedFile dir, String requirePrefix,
    List<Asset> implicitDependencies);
```

By having a `requirePrefix` parameter, the model can enforce a namsespace within an asset-container, and parent asset plug-ins can control the structure of the discovered assets. By having an `implicitDependencies` parameter, parent asset plug-ins can force assets to depend on logical _asset-locations_, when that makes sense.