# Changelog

### Version 0.1.7.0

* Moved essential option functionality into the actual struct:
  * Allows cleaner explicit type specification in `Match`.
  * Allows access to central functionality without manually having to import namespace.
* Minor improvements in XML documentation.

### Version 0.1.6.0

* Added unsafe value retrieval.
  * Resides in a dedicated `Optional.Unsafe` namespace.

### Version 0.1.5.0

* Added equality testing, hashing and string conversion.
* Added method, `Or`, to specify an alternative value ahead of time.

### Version 0.1.0.0

* Initial version