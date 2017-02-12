This page describes how to implement a custom URI scheme and register it with a container.

# Operation
URI dereferencing is the act of resolving the value or resource referenced by a compound URI. It is performed by a URI handler, typically _com.innerfunction.uri.StandardURIHandler_, which performs the following procedure when dereferencing a URI:

* First, the URI's scheme name is read and the URI handler checks that it has a specific handler for the scheme;
* Next, the URI handler iterates over each of the URI's parameters and dereferences them. This requires the URI handler to recursively resolve the value referenced by the URI the parameter is bound to.
* The URI handler then asks the scheme handler to dereference the URI, passing both the URI and the resolved parameter values.

# URIScheme
Custom URI schemes need to implement the _com.innerfunction.uri.URIScheme_ interface. The interface declares a single method, `dereference`, accepting two arguments:

* `uri`: The URI to be dereferenced, as an instance of _com.innerfunction.uri.CompoundURI_.
* `params`: The resolved values of the URI's parameters. Provided as a map of parameter names to values.

# RelativeURIScheme
Some URI schemes support relative URIs; e.g. a file based scheme allows partial paths to be described relative to some other absolute path. Schemes supporting relative URIs should implement the _com.innerfunction.uri.RelativeURIScheme_ interface. This interface is a sub-class of _URIScheme_ which declares one additional method, `resolveAgainst`, accepting two arguments:

* `uri`: The URI to be resolved. This may be an absolute or relative URI.
* `reference`: A reference URI; must be an absolute URI against which the first argument can be resolved.

The method must return an absolute form for its first argument.

# Registering schemes
Scheme handlers can be registered with a URI handler by calling its `addHandlerForScheme` method, which allows the scheme handler to be associated with a specified scheme name.

Scheme handlers can also be registered through the app container by creating a configuration file for the scheme handler class, and saving the file in the app project under _/assets/SCFFLD/schemes_, using the name of the scheme as the filename (e.g. _/assets/SCFFLD/schemes/temp.json_ for a scheme named _temp:_).

# Resource vs bare values
Schemes may return bare values (i.e. objects of any type) or may wrap their result in an _Resource_ instance. A resource return type is useful when the underlying data either (i) can be converted between, and has useful representations in different types (e.g. as a string, number or boolean); (ii) when the data has been read from a file (in which case an instance of _FileResource_ should be used); or (iii) the data has been read from the app's _assets_ or _resources_ locations (in which case an instance of _AnRResource_ should be used); or (iv) when it is useful for the result to have the URI it has been fetched from available.
