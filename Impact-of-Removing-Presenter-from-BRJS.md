# Dependent on Presenter
* `br-component` - may be removed 
* `br-test` - no value in keeping it here
* `br-viewhandler-tests_NODIST` - has to be removed because it is testing a Presenter component
* `br/resources/aliasDefinitions` - we can just remove the Presenter-related aliases
* `presenter-formatter-tests_NODIST` - has to be removed because it is testing a Presenter component
* `presenter-knockout` - has to be removed because it is only a dependency of Presenter
* Dashboard - may be replaced with Knockout
* `brjs-sdk/build-resources/includes/sdk/jsdoc-toolkit-resources/jsdoc-conf.json` - may be removed from the `exclude` list

# Other libraries to be removed
* `br-component`
* `presenter-knockout`

## Dependent on Component
* `br-knockout` - what it is
* `br-workbench`
* Workbench template
* Dashboard