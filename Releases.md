This page lists all the available releases of the tool.Latest available release is always presented first. Previous releases are listed to keep a trace of the changes, but shouldn't be used if a newer version is available. Note that you can also check the ongoing modifications in the [CHANGELOG.MD](https://github.com/atlanmod/NeoEMF/blob/master/CHANGELOG.md) file at the root of the project repository.

## 1.0.1 (*Latest*) - 2017-01-16
[Release Notes]() | [Download Sources]() | [Update Site]()

### Summary
Core modularization to ease new backend integration: all the supported backends are now defined as sub-project of the `data` module. The `Logger` has been updated to work in a dedicated thread, limiting its impact on the application performance. We have improved and rewritten a large part of the JavaDoc and published it on [NeoEMF website](https://atlanmod.github.io/NeoEMF/releases/latest/doc/). Tests are not modular and can be executed on all the supported backends, this allows to develop high quality implementations that benefit of existing tests. We also fixed few issues and updated the dependencies with the latest EMF release. See the [changelog](###Changelog) for a complete description of the updates.

### Changelog

#### Structure
* `datastore` packages become `data`
* Backend implementations are now placed under the `fr.inria.atlanmod.neoemf.data` package
* `graph` package is replaced by `data`: no more structural differentiation in the package structure
* `***Map***` classes representing the MapDB implementation are replaced by `***MapDb***`
* Generalization of `PersistenceURI` and its sub-classes
* Addition of new common annotations: `@VisibleForTesting` and `@Experimental`
* `Logger` is now fully-concurrent and extensible: We can use different parallel `Logger`s. However, these loggers keep the call order.
* Generalization `BundleActivator`s

#### Back-ends
* Integration of a new key-value backend implementation: BerkeleyDB *(experimental)*.
* `ClassInfo` and `ContainerInfo` have now static constructor methods: `from()` and `of()`


#### Tests
* Contextualization of tests: One test-case can be executed by several back-end implementations according to the current `Context` defined by `@Parameterized.Parameters`
* Test-cases are now tagged
* Preparation of tests for a future integration of JUnit 5
* Externalization JUnit `Rule`s
* Reorganization of `@After`/`@Before` methods
* `All***` classes become `Abstract***`
* Remove `NeoAssertions` class and its related custom `Builder`s

#### Documentation
* JavaDoc has been completely revised and completed.
* Addition of new JavaDoc tags: `@future` and `@note`

#### Bug Fixes
* Fixed [issue #51](https://github.com/atlanmod/NeoEMF/issues/51): Concurrent `Executor` in `Logger` did not stop with the JVM
* Fixed [issue #52](https://github.com/atlanmod/NeoEMF/issues/52): Partial fix with a `try...catch`

#### Dependencies
- Added OSGI dependency `org.osgi`: `6.0.0`
- Removed OSGI implementation dependency `org.eclipse.osgi`
- Upgraded `org.eclipse.emf:***` dependencies from `2.11.0` to `2.12.0`

## 1.0.0 - 2016-12-06
[Release Notes](https://github.com/atlanmod/NeoEMF/releases/tag/v1.0.0) | [Download Sources](https://github.com/atlanmod/NeoEMF/archive/v1.0.0.zip) | [Update Site](https://atlanmod.github.io/NeoEMF/releases/1.0.0/plugin/)

Initial release of the tool. This first release defines the core components of the framework and the supported backends.

* Core API defninition
  * Extension of the EMF API with PersistentResource and PersistentEObject
  * Abstract backend architecture
  * Support for persistent and transient backends
  * Enhanced *load/save* mechanism to support NeoEMF options
* Support for Blueprints databases
  * Complete model-to-Blueprints mapping
  * Neo4j convenience wrapper
* Support for MapDB databases
* Support for HBase databases
* IO module
  * Efficient XMI-to-Blueprints parser
* Benchmarks for all the supported backends
  * Comparison with the default XMI serialization
  * Comparison with CDO
  * Model traversal queries
