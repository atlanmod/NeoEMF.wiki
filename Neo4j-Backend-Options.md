# Neo4j Backend Options

You can customize Neo4j Backend with several options which are passed to the resource using the standard `save` and `load` methods.

Available options can be found in [BlueprintsNeo4jResourceOptions](https://github.com/atlanmod/NeoEMF/blob/master/graph/blueprints-neo4j/src/main/java/fr/inria/atlanmod/neoemf/graph/blueprints/neo4j/resources/BlueprintsNeo4jResourceOptions.java) class.

Note that Neo4j backend is a specific implementation of Blueprints backend, and can also be parametrized with the associated [Blueprints Backend Options](Blueprints Backend Options).

## Example

    Map<Object,Object> options = new HasMap<Object,Object>();
    options.put(BlueprintsNeo4jResourceOptions.OPTIONS_BLUEPRINTS_NEO4J_CACHE_TYPE,
        BlueprintsNeo4jResourceOptions.CACHE_TYPE.SOFT);
    options.put(BlueprintsNeo4jResourceOptions.OPTIONS_BLUEPRINTS_NEO4J_USE_MEMORY_MAPPED_BUFFERS,
        false);
    try {
        resource.save(options);
    } catch(IOException e) {
        e.printStackTrace();
    }
