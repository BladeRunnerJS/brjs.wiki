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
* `br-component` - may be replaced with Knockout Components. This offers pretty much the same functionality, and it's also constructed based on a template and a view model.
* `presenter-knockout`

## Dependent on Component
* `br-knockout` - implements `br-component`, which we can now replace with Knockout Component.
* `br-workbench`
* Workbench template
* Dashboard

# New location of Presenter
Pros of keeping it on GitHub:
* Used by the CT team
* Easy to retrieve by other teams if the need arises

Cons of keeping it on GitHub:
* The BRJS team will have to maintain it
* To consider: would other users prefer to use it instead of directly the Knockout library?