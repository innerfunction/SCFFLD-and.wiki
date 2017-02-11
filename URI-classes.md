This page describes the contents of the _com.innerfunction.uri_ package. The code in this package provides the core implementation of SCFFLD's internal URI system.

# URIHandler
An interface for dereferencing internal URIs.

# SchemeHandler
An interface implemented by URI scheme handlers.

# CompoundURI
A class used to parse compound URI strings, and to represent the fields of a parsed URI.

# Resource
A class used as a wrapper for values returned by some URI schemes when URIs are resolved. Provides methods for accessing the underlying value in a variety of data formats.

# FileResource
A subclass of _Resource_ representing a value read from a file, i.e. a value returned by a file based URI scheme.

# AnRResource
A subclass of _Resource_ used to represent values read from the app's _resources_ or _assets_ file system.

# StandardURIHandler
The standard implementation of the _URIHandler_ interface.

# StringSchemeHandler
The handler for the _s:_ URI scheme; an example of one of the simplest possible URI handlers.

# FileBasedScheme
A handler for the different file based schemes (e.g. _app:_ or _cache:_).

# AnRBasedScheme
A handler for URI schemes which read data from the app's resources or _assets_ file system.

# LocalScheme
The implementation of the _local:_ URI scheme.

# DirmapScheme
The implementation of the _dirmap:_ URI scheme.