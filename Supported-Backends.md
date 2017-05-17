NeoEMF is designed to be easily extensible with new backends. The current version of the framework embeds three implementations that are optimized for specific modeling operations.

## Available Backends

NeoEMF currently supports three different backends:

* **MapDB**: relies on [MapDB](http://www.mapdb.org/) in-memory / on-disk maps to store model elements. This backend has been designed to provide fast access to atomic operations, such as accessing a single element/attribute and navigating a single reference. This implementation is optimized for EMF API-based accesses which typically generates this kind of atomic and fragmented queries calls on the model.
* **Blueprints**: relies on the [Tinkerpop Blueprints interface](https://github.com/tinkerpop/blueprints/wiki) to access graph databases. The current implementation embeds a Neo4j wrapper for convenience purposes, but Blueprints also allows to access any NoSQL database implementing the Tinkerpop stack, such as [OrientDB](http://orientdb.com/) or [Titan](http://titan.thinkaurelius.com/). This backend has been designed to benefit from the rich traversal features that graph databases provide, such as fast shortest-path computation, or efficient processing of complex navigation paths. These advanced query capabilities have been used in the [Mogwaï](https://github.com/atlanmod/Mogwai) tool that maps OCL expressions to graph traversals.
* **HBase**: relies on the distributed nature of the column-based datastore to enable the development of distributed MDE-based applications. In contrast
with the previous implementations, the HBase backend offers concurrent read/write
capabilities and guarantees ACID properties at model element level. It exploits the wide
availability of distributed clusters in order to distribute intensive read/write workloads
across datanodes. The distributed nature of this persistence solution is used in the
[ATL-MR tool](https://github.com/atlanmod/org.eclipse.atl.atlMR), a distributed engine for model transformations in the ATL language on
top of MapReduce.

## Supported Versions

The table below summarizes the versions of each backend that are currently supported by NeoEMF.

Backend | Version
--- | ---
Blueprints | 2.6.0
Neo4j* | 1.9.6
MapDB | 3.0.2
HBase | 1.2.4
Hadoop** | 2.7.3

\* Neo4j is supported through the Blueprints interface.

\** Hadoop is internally used by the HBase implementation.
