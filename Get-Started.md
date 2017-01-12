## Initialize NeoEMF

### Add a Persistence Backend Factory

In order to use NeoEMF, you first need to register a persistence backend factory (concrete subclass of [PersistenceBackendFactory][persistenceBackendFactory-link]).
This factory is responsible of the creation of the persistence backend (concrete subclass of [PersistenceBackend][persistenceBackend-link]) that is in charge of
the model storage.

Persistence backend factories bundled with NeoEMF are:
 - Neo4j under the Blueprints API (dedicated page [here][neo4j-link])
 - MapDB (dedicated page [here][mapdb-link])
 - HBase (dedicated page [here][hbase-link])

#### Neo4j under Blueprints API

```java
PersistenceBackendFactoryRegistry.register(BlueprintsURI.SCHEME, BlueprintsPersistenceBackendFactory.getInstance());
```
#### MapDB
```java
PersistenceBackendFactoryRegistry.register(MapURI.SCHEME, MapPersistenceBackendFactory.getInstance());
```
#### HBase
```java
PersistenceBackendFactoryRegistry.register(HBaseURI.SCHEME, HBasePersistenceBackendFactory.getInstance());
```
### Register the Persistent Resource Factory

As regular EMF initialization, you need to register the [PersistentResourceFactory][persistentResourceFactory-link] implementation in the resource set
specifying the URI protocol. Each backend implementation provides a subclass of [PersistenceURI][neoUri-link] to ease protocol definition.
Note that the associated [PersistentResourceFactory][persistentResourceFactory-link] and the created [PersistentResource][persistentResource-link] do not depend on the selected backend.

#### Neo4j under Blueprints API
```java
ResourceSet resSet = new ResourceSetImpl();
resSet.getResourceFactoryRegistry().getProtocolToFactoryMap().put(BlueprintsURI.SCHEME, PersistentResourceFactory.getInstance());
Resource resource = resSet.createResource(BlueprintsURI.createFileURI(new File("path_to_neodb")));
```
#### MapDB
```java
ResourceSet resSet = new ResourceSetImpl();
resSet.getResourceFactoryRegistry().getProtocolToFactoryMap().put(MapURI.SCHEME, PersistentResourceFactory.getInstance());
Resource resource = resSet.createResource(MapURI.createFileURI(new File("path_to_mapdb")));
```
#### HBase
```java
ResourceSet resSet = new ResourceSetImpl();
resSet.getResourceFactoryRegistry().getProtocolToFactoryMap().put(HBaseURI.SCHEME, PersistentResourceFactory.getInstance());
Resource resource = resSet.createResource(HBaseURI.createURI("hbaseHost", "hbasePort", "modelURI"));
```

Once this two initialization steps has been performed, the resulting resource can be used as a regular EMF [Resource][resource-link].

## Save a Resource
```java
/* Saving depending on the backend */
resource.save(PersistenceOptionsBuilder.noOption());
```
## Load an existing Resource
```java
/* Loading depending on the backend */
resource.load(PersistenceOptionsBuilder.noOption());
```
## Modify an existing Resource
### Neo4j under Blueprints API
```java
PersistenceBackendFactoryRegistry.register(BlueprintsURI.SCHEME, BlueprintsPersistenceBackendFactory.getInstance());
ResourceSet resSet = new ResourceSetImpl();
resSet.getResourceFactoryRegistry().getProtocolToFactoryMap().put(BlueprintsURI.SCHEME, PersistentResourceFactory.getInstance());
Resource resource = resSet.createResource(BlueprintsURI.createFileURI(new File("path_to_neodb")));

// Load the resource
resource.load(BlueprintsOptionsBuilder.noOption());

// Perform modifications
MyClass myClass = (MyClass) resource.getContents().get(0);
myClass.setName("NewName");

// Save the modifications
resource.save(BlueprintsOptionsBuilder.noOption());

// Unload the resource and shutdown the database engine
if (resource instanceof PersistentResource) ((PersistentResource) resource).close();
else resource.unload();
```
### MapDB 
```java
PersistenceBackendFactoryRegistry.register(MapURI.SCHEME, MapPersistenceBackendFactory.getInstance());
ResourceSet resSet = new ResourceSetImpl();
resSet.getResourceFactoryRegistry().getProtocolToFactoryMap().put(MapURI.SCHEME, PersistentResourceFactory.getInstance());
Resource resource = resSet.createResource(MapURI.createFileURI(new File("path_to_neodb")));

// Load the resource
resource.load(MapOptionsBuilder.noOption());

// Perform modifications
MyClass myClass = (MyClass) resource.getContents().get(0);
myClass.setName("NewName");

// Save the modifications
resource.save(MapOptionsBuilder.noOption());

// Unload the resource and shutdown the database engine
if (resource instanceof PersistentResource) ((PersistentResource) resource).close();
else resource.unload();
```
## Backend Specific Options

NeoEMF can handle backend specific options using the standard option mechanism (a Map containing options as key-value pairs provided as a parameter at Resource loading and saving).
See backend specific pages to have the list of available options.

| Module      | Resources options                          | Store options                        |
|-------------|:------------------------------------------:|:------------------------------------:|
| Common      | [Resource][commonResourceOptions-link]     | [Store][commonStoreOptions-link]     |
| Blueprints  | [Resource][blueprintsResourceOptions-link] | [Store][blueprintsStoreOptions-link] |
| Neo4j       | [Resource][neo4jResourceOptions-link]      |                                      |
| MapDB       |                                            | [Store][mapdbStoreOptions-link]      |
| HBase       | [Resource][hbaseResourceOptions-link]      |                                      |


[persistenceBackendFactory-link]: https://github.com/atlanmod/NeoEMF/blob/master/neoemf-core/src/main/java/fr/inria/atlanmod/neoemf/data/PersistenceBackendFactory.java
[persistenceBackend-link]: https://github.com/atlanmod/NeoEMF/blob/master/neoemf-core/src/main/java/fr/inria/atlanmod/neoemf/data/PersistenceBackend.java
[persistentResourceFactory-link]: https://github.com/atlanmod/NeoEMF/blob/master/neoemf-core/src/main/java/fr/inria/atlanmod/neoemf/resource/PersistentResourceFactory.java
[persistentResource-link]: https://github.com/atlanmod/NeoEMF/blob/master/neoemf-core/src/main/java/fr/inria/atlanmod/neoemf/resource/DefaultPersistentResource.java
[resource-link]: http://download.eclipse.org/modeling/emf/emf/javadoc/2.11/org/eclipse/emf/ecore/resource/Resource.html
[neoUri-link]: https://github.com/atlanmod/NeoEMF/blob/master/neoemf-core/src/main/java/fr/inria/atlanmod/neoemf/util/PersistenceURI.java
[commonResourceOptions-link]: https://github.com/atlanmod/NeoEMF/blob/master/neoemf-core/src/main/java/fr/inria/atlanmod/neoemf/option/PersistentResourceOptions.java
[commonStoreOptions-link]: https://github.com/atlanmod/NeoEMF/blob/master/neoemf-core/src/main/java/fr/inria/atlanmod/neoemf/option/CommonStoreOptions.java
[blueprintsResourceOptions-link]: https://github.com/atlanmod/NeoEMF/blob/master/neoemf-data/blueprints/core/src/main/java/fr/inria/atlanmod/neoemf/data/blueprints/option/BlueprintsResourceOptions.java
[blueprintsStoreOptions-link]: https://github.com/atlanmod/NeoEMF/blob/master/neoemf-data/blueprints/core/src/main/java/fr/inria/atlanmod/neoemf/data/blueprints/option/BlueprintsStoreOptions.java
[neo4jResourceOptions-link]: https://github.com/atlanmod/NeoEMF/blob/master/neoemf-data/blueprints/neo4j/src/main/java/fr/inria/atlanmod/neoemf/data/blueprints/neo4j/option/BlueprintsNeo4jResourceOptions.java
[mapdbStoreOptions-link]: https://github.com/atlanmod/NeoEMF/blob/master/neoemf-data/map/mapdb/src/main/java/fr/inria/atlanmod/neoemf/data/mapdb/option/MapDbStoreOptions.java
[hbaseResourceOptions-link]: https://github.com/atlanmod/NeoEMF/blob/master/neoemf-data/hbase/src/main/java/fr/inria/atlanmod/neoemf/data/hbase/option/HBaseResourceOptions.java
[neo4j-link]: https://github.com/atlanmod/NeoEMF/tree/master/neoemf-data/blueprints/neo4j
[mapdb-link]: https://github.com/atlanmod/NeoEMF/tree/master/neoemf-data/map/mapdb
[hbase-link]: https://github.com/atlanmod/NeoEMF/tree/master/neoemf-data/hbase