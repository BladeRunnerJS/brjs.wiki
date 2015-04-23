The `BundleSet` interface currently offers the following methods:

```
public BundlableNode getBundlableNode();
	
public List<LinkedAsset> seedAssets();
	
public List<LinkedAsset> getLinkedAssets();
	
public List<Asset> getAssets(String... prefixes);
	
public <AT extends Asset> List<AT> getAssets(List<String> prefixes, Class<? extends AT> assetType);
	
public List<Asset> getAssets(List<String> prefixes, List<Class<? extends Asset>> assetTypes);
	
public List<SourceModule> getSourceModules();
	
public <AT extends SourceModule> List<AT> getSourceModules(Class<? extends AT> assetType);
	
public List<SourceModule> getSourceModules(List<Class<? extends SourceModule>> assetTypes); 
```

There are 2 possible issues that I would like to point out:

1. Assets may not be retrieved without specifying the prefixes. There is no method to retrieve all available assets, no matter the prefix.
2. It is not clear what differentiates tha last 7 methods within the interface, because the return types are all types that extend each other.

