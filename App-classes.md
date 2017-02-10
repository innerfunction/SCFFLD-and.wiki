The page describes the contents of the _com.innerfunction.scffld.app_ package. This code group implements the app container and its supporting functions.

# AppContainer
A subclass of _Container_ providing some additional functionality needed to run a configuration within an app, including:

* Mappings for additional URI schemes (see following sections);
* Methods for loading the app configuration;
* Methods for launching activities to display SCFFLD views;
* Methods for adding device and platform information to the configuration context;
* Message handling and routing.

# PostScheme
A handler for the _post:_ URI scheme, used for posting messages to named components.

# MakeScheme
A handler for the _make:_ URI scheme, used to instantiate objects from configuration patterns.

# NamedScheme
A handler for the _named:_ URI scheme, used to resolved named components within the container.

# NewScheme
A handler for the _new:_ URI scheme, used to instantiate objects by type or class name.

# SCFFLDActivity
A subclass of the standard Android _Activity_ class providing SCFFLD specific functionality.

# SCFFLDApplication
A subclass of the standard Android _Application_ class, used to load and start SCFFLD based apps.

# ViewController
SCFFLD provides a light-weight alternative to Fragments for describing UI view components. See the [view controller](View-controller) page.

# LayoutManager
A class for loading Android layouts and populating them with SCFFLD views.