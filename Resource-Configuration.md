# Resource Configuration

NeoEMF allows a fine customization of persistence backends and stores through the standard EMF `save` and `load` methods.
Core component provides generic store options, while backend-specific component provide additionnal store and database configuration.

Note that we differenciate [Store Options](#store-options) and [Database Options](#database-options): the first ones are customization at NeoEMF level (application caches, logging ...), while the second ones are customization of the databases (size of the database cache, performance tunning ...).

## Store Options

Store Options are used to configure NeoEMF at the application level: in-memory caching, logging, etc.
Available store options are divided into two categories: [general store options](#general-store-options), which can be used regardless the persistence backend, and backend specific store options ([blueprints](#blueprints-store-options) and [mapDB](#mapdb-store-options)), available for specific implementations. 

### General Store Options

General store options are available for all the supported backend. They are listed in the [PersistentResourceOptions interface](https://github.com/atlanmod/NeoEMF/blob/master/core/src/main/java/fr/inria/atlanmod/neoemf/resources/PersistentResourceOptions.java).

* **LOGGING**: enables logging
* **IS_SET_CACHING**: caches the results of `isSet()` calls to limit database accesses
* **SIZE_CACHING**: caches the result of `size()` on multi-valued collection
* **ESTRUCTURALFEATURE_CACHING**: caches the values of accessed EStructuralFeatures to limit database accesses
* **LOADED_OBJECT_COUNTER_LOGGING**: logs the number of objects loaded from the database during the execution (used for benchmarking)

**Important**: Store options (general and backend-specific) are only taken into account for a loaded or saved resource. For example, if you want to use an LOGGING store to create a model with massive insertions, you will first need to save the empty resource with the LOGGING option.

    // [...]
    // Create a new resource
    Resource r = resourceSet.createResource(myURI);
    // Create the map holding the options
    Map<Object,Object> options = new HashMap<Object,Object>();
    List<Object> storeOptions = new ArrayList<Object>();
    storeOptions.add(PersistentResourceOptions.LOGGING);
    options.put(PersistentResourceOptions.STORE_OPTIONS,storeOptions);
    // Give the options to the resource
    r.save(options);
    // [Perform the massive insertion here]
    // Commit the modifications (if necessary)
    r.save(options);

### Blueprints Store Options

Blueprints implementation provides additional store options, which are only supported for Blueprints backends.
They are listed in the [BlueprintsResourceOption interface](https://github.com/atlanmod/NeoEMF/blob/master/core/src/main/java/fr/inria/atlanmod/neoemf/resources/PersistentResourceOptions.java)

* **DIRECT_WRITE** (default): propagate model modifications directly to the database
* **AUTOCOMMIT**: commits the modification to the database regularly

Note that when the Blueprints implementation is a transactional database (for example the Neo4j implementation) DIRECT_WRITE option will propagate the modification into a transaction, that is committed when the resource is saved. This transaction may grow significantly if many operations are performed before a resource `save` call. The AUTOCOMMIT option get around this problem by committing regularly the transaction to the database.

### MapDB Store Options

As Blueprints implementation, MapDB implementation provides additional store options. The are listed in the [MapResourceOptions interface](https://github.com/atlanmod/NeoEMF/blob/master/map/src/main/java/fr/inria/atlanmod/neoemf/map/resources/MapResourceOptions.java).

* **DIRECT_WRITE** (default): propagate model modifications directly to the database
* **DIRECT_WRITE_WITH_LISTS**: caches multi-valued features (lists) to limit database accesses
* **DIRECT_WRITE_WITH_INDEXES**: caches object index in multi-valued features (lists) to limit database accesses and computation overhead
* **CACHED_MANY**: caches EStructuralFeature values to limit database accesses

## Database Options

Database Options are used to customize the backend behavior. As they are strongly related to each backend, there is no generic database options (the definition of some usage profiles are an on-going work). Database options are set using the standard resource `save` and `load` mechanisms.

### Blueprints Options

NeoEMF uses resource options to specify which Blueprints implementation should be used to store the model.
This option is passed to the resource using the _options_ map with the key **OPTIONS_BLUEPRINTS_GRAPH_TYPE** (defined in the [BlueprintsResourceOptions interface](https://github.com/atlanmod/NeoEMF/blob/master/graph/blueprints/src/main/java/fr/inria/atlanmod/neoemf/graph/blueprints/resources/BlueprintsResourceOptions.java)). Available values are:

* **OPTIONS_BLUEPRINTS_GRAPH_TYPE_DEFAULT** ([BlueprintsResourceOptions](https://github.com/atlanmod/NeoEMF/blob/master/graph/blueprints/src/main/java/fr/inria/atlanmod/neoemf/graph/blueprints/resources/BlueprintsResourceOptions.java)): default implementation using Blueprints TinkerGraph, an in-memory graph that can be serialized. This backend is used to hold transient resources (which have not been persisted) and does not aim to scale to very large models.
* **OPTIONS_BLUEPRINTS_TYPE_NEO4J** ([BlueprintsNeo4jResourceOptions](https://github.com/atlanmod/NeoEMF/blob/master/graph/blueprints-neo4j/src/main/java/fr/inria/atlanmod/neoemf/graph/blueprints/neo4j/resources/BlueprintsNeo4jResourceOptions.java)): Neo4j implementation. It is for the moment the only Blueprints implementation available, and should be used to manage large models.

The example below shows how these parameters can be passed to the resource. As store options, Blueprints graph types are taken into account only after a `save` or `load` call. Note that it is not possible to load a model which has been persisted in a given implementation to another one.

    // [...]
    // Create a new resource
    Resource r = resourceSet.createResource(myURI);
    // Create the map holding the options
    Map<Object,Object> options = new HashMap<Object,Object>();
    List<Object> storeOptions = new ArrayList<Object>();
    // [Define some store options]
    options.put(
        BlueprintsResourceOptions.OPTIONS_BLUEPRINTS_GRAPH_TYPE,
        BlueprintsNeo4jResourceOptions.OPTIONS_BLUEPRINTS_TYPE_NEO4J);
    // Give the options to the resource
    r.save(options);
    // [Use the resource with Neo4j backend enabled]

### Neo4j Options (Blueprints Implementation)

[BlueprintsNeo4jResourceOptions interface](https://github.com/atlanmod/NeoEMF/blob/master/graph/blueprints-neo4j/src/main/java/fr/inria/atlanmod/neoemf/graph/blueprints/neo4j/resources/BlueprintsNeo4jResourceOptions.java) lists several options to customize Neo4j database (accessed under the blueprints backend). They are passed to the resource through the _options_ map. The table below describes the keys and the values of the available options:

Option Map Key | Option Map Value
---------------|-----------------
OPTIONS_BLUEPRINTS_NEO4J_CACHE_TYPE | CACHE_TYPE.NONE <br/>CACHE_TYPE.SOFT <br/> CACHE_TYPE.WEAK <br/>CACHE_TYPE.STRONG
OPTIONS_BLUEPRINTS_NEO4J_USE_MEMORY_MAPPED_BUFFERS | USE_MEMORY_MAPPED_BUFFER.TRUE <br/>USE_MEMORY_MAPPED_BUFFER.FALSE
OPTIONS_BLUEPRINTS_NEO4J_STRINGS_MAPPED_MEMORY | String value (e.g. "64M")
OPTIONS_BLUEPRINTS_NEO4J_ARRAYS_MAPPED_MEMORY | String value (e.g. "64M")
OPTIONS_BLUEPRINTS_NEO4J_NODES_MAPPED_MEMORY | String value (e.g. "64M")
OPTIONS_BLUEPRINTS_NEO4J_PROPERTIES_MAPPED_MEMORY | String value (e.g. "64M")
OPTIONS_BLUEPRINTS_NEO4J_RELATIONSHIPS_MAPPED_MEMORY | String value (e.g. "64M")