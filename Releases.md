This page lists all the available releases of the tool.Latest available release is always presented first. Previous releases are listed to keep a trace of the changes, but shouldn't be used if a newer version is available. Note that you can also check the ongoing modifications in the [CHANGELOG.MD](https://github.com/atlanmod/NeoEMF/blob/master/CHANGELOG.md) file at the root of the project repository.

## 1.0.1 (Latest)

## 1.0.0
[![Release Notes](http://neoemf.com/img/github.svg)](https://github.com/atlanmod/NeoEMF/releases/tag/v1.0.0)

[Release Notes](https://github.com/atlanmod/NeoEMF/releases/tag/v1.0.0) | [download sources](https://github.com/atlanmod/NeoEMF/archive/v1.0.0.zip) | [update site](https://atlanmod.github.io/NeoEMF/releases/1.0.0/plugin/)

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
