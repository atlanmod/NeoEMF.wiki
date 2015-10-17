# Resource Configuration

NeoEMF allows a fine customization of persistence backends and stores through the standard EMF `save` and `load` methods.
Core component provides generic store options, while backend-specific component provide additionnal store and database configuration.

Note that we differenciate Store Options and Database Options: the first ones are customization at NeoEMF level (application caches, logging ...), while the second ones are customization of the databases (size of the database cache, performance tunning ...).

## Store Options
### General Store Options

General store options are available for all the supported backend. They are listed in the [PersistentResourceOptions interface](https://github.com/atlanmod/NeoEMF/blob/master/core/src/main/java/fr/inria/atlanmod/neoemf/resources/PersistentResourceOptions.java).

* LOGGING: enables logging
* IS_SET_CACHING: caches the results of `isSet()` calls to limit database accesses
* SIZE_CACHING: caches the result of `size()` on multi-valued collection
* ESTRUCTURALFEATURE_CACHING: caches the values of accessed EStructuralFeatures to limit database accesses
* LOADED_OBJECT_COUNTER_LOGGING: logs the number of objects loaded from the database during the execution (used for benchmarking)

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

* DIRECT_WRITE (default): propagate model modifications directly to the database
* AUTOCOMMIT: commits the modification to the database regularly

Note that when the Blueprints implementation is a transactional database (for example the Neo4j implementation) DIRECT_WRITE option will propagate the modification into a transaction, that is committed when the resource is saved. This transaction may grow significantly if many operations are performed before a resource `save` call. The AUTOCOMMIT option get around this problem by committing regularly the transaction to the database.

### MapDB Store Options

As Blueprints implementation, MapDB implementation provides additional store options. The are listed in the [MapResourceOptions interface](https://github.com/atlanmod/NeoEMF/blob/master/map/src/main/java/fr/inria/atlanmod/neoemf/map/resources/MapResourceOptions.java).

* DIRECT_WRITE (default): propagate model modifications directly to the database
* DIRECT_WRITE_WITH_LISTS: caches multi-valued features (lists) to limit database accesses
* DIRECT_WRITE_WITH_INDEXES: caches object index in multi-valued features (lists) to limit database accesses and computation overhead
* CACHED_MANY: caches EStructuralFeature values to limit database accesses

## Database Options

TODO