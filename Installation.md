There are currently a couple of ways to use the SDK within a project.

# AAR file
AAR files are available in the _releases_ folder under the project root. To use these in a project, copy the AAR file into the project's _libs_ folder and then make the following modifications to the project's _build.gradle_ file:

```groovy
repositories {
    flatDir {
        dirs 'libs'
    }
}

dependencies {
    compile 'com.innerfunction:scffld:0.9.1@aar'
}
```

(Make sure that the version number in the _dependencies_ section matches the AAR file's version).

# Git submodule
The _SCFFLD-and_ repository can be included in an app project as a git submodule. This includes all SCFFLD source code in the app project, and is useful if you want to debug or play around with the core SCFFLD source.

To add SCFFLD as a submodule to an app project -
* Run `git submodule add git@github.com:innerfunction/SCFFLD-and.git` within the project root directory  (or change the repo URL to _https://github.com/innerfunction/SCFFLD-and.git_ if not using SSH).
* Depending on your git version, you may then need to run `git submodule init` followed by `git submodule update` to initialize and download the SCFFLD module if it wasn't automatically cloned when the submodule was added.
* Add a reference to the SCFFLD module and its location to the project's _settings.gradle_:
```groovy
include ':app', ':scffld'
project(':scffld').projectDir = new File('SCFFLD-and/SCFFLD')
```
* Add SCFFLD as a dependency to the project's _build.gradle_:
```groovy
dependencies {
    compile project(':scffld')
}
```

See the [git documentation](https://git-scm.com/docs/git-submodule) for more details on how to use submodules.