Caplin developers can work around the unreliability we've been seeing with `codehaus.org` by creating a `~/.gradle/init.gradle` file containing these contents:

```
allprojects {
  repositories {
    maven { url "http://artifactory.caplin.com/repo1/"; }
    maven { url "http://bladerunnerjs.github.io/brjs-build-dependencies/repo"; }
    mavenCentral()
  }
}
```
