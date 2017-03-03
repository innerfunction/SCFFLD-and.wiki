SCFFLD provides the _com.innerfunction.scffld.app.ViewController_ class as a lightweight alternative to the Android Fragments.

Like a Fragment, a _ViewController_ allows a modular portion of a UI's appearance and behaviour to be described within a single class. A screen within the UI can be described using a single view controller instance, or as multiple separate view controllers compounded into a single root view controller instance.

# Lifecycle
View controllers provide a simplified and well-defined life cycle, compared to fragments. A view controller life cycle has the following states:

* `Instantiated`: A view controller's initial state after class instantiation.
* `Attached`: Entered once the view controller has been attached to an activity.
* `Started`: Entered once the parent activity has been started.
* `Running`: Entered once the view controller is fully active, i.e. is fully visible on screen.
* `Paused`: Entered when the view controller is temporarily suspended, e.g. if hidden on screen by another view.
* `Stopped`: Entered when the the parent activity is stopped.
* `Destroyed`: Entered when detached from the parent activity, immediately before the view instance is discarded.

Any view controller instance will move reliably and predictably through all relevant states (e.g. a view will always transition through _Instantiated_, _Attached_ and _Started_ before entering _Running_).

# Title bars
View controllers provide a `titleBar` property which allows a title and and actions for the view to be configured and then displayed in the activity's action bar. Title bars also support compounded behaviour, allowing a view controller composed of multiple child view controllers to display actions defined on those child view controllers.

# Layouts
View controllers can be configured to load and display a named layout, using its `layoutName` property. For example, setting `layoutName` to `accountscreen` will load the layout named _accountscreen.xml_ from the app's layout resources.

A layout may contain placeholder views which are replaced at runtime with view components instantiated by the SCFFLD container. This works as follows:

* Placeholder views are defined in the layout with a unique _id_ attribute. (The placeholder can be any type of view, but normally an empty _View_ element is all that is required).
* The view controller used to load the layout is configured with the replacement views using its _layoutComponents_ property. This is a map of view component IDs or names onto component configurations; the SCFFLD container will instantiate and configure the components before injecting the component map into the view controller.
* After the view controller loads its layout, it iterates over the map of view components and checks if the layout contains a view element with a matching ID; if a match is found then it replaces the view in the element with the matching view component.

# Message routing
A view controller will automatically route messages to named child components contained by it.

# Activities
The standard UI pattern used by SCFFLD is to put all UI specific code within sub-classes of _ViewController_ and then to use the standard _ViewControllerActivity_ to display those views.

It is possible to use SCFFLD with custom activity classes, but some SCFFLD functionality may be lost.
