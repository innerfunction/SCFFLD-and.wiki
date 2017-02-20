There are currently a couple of ways to use the SDK within a project.

# AAR file
AAR files are available in the _releases_ folder under the project root. Copy these into a project's _libs_ folder to use.

# Git submodule
The _SCFFLD-and_ repository can be included in an app project as a git submodule. This includes all SCFFLD source code in the app project, and is useful if you want to debug or play around with the core SCFFLD source.

To add SCFFLD as a submodule to an app project -
* Run `git submodule add git@github.com:innerfunction/SCFFLD-and.git SCFFLD-and` within the project root directory  (or change the repo URL to _https://github.com/innerfunction/SCFFLD-and.git_ if not using SSH).
* Run `git submodule init` followed by `git submodule update` to initialize and download the SCFFLD module.

See the [git submodule documentation](https://git-scm.com/docs/git-submodule) for more details.