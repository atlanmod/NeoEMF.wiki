This page references the package and class naming conventions used in NeoEMF. Please make sure to follow these rules if you want to [contribute to the framework](How-To-Contribute), this will ease future discussions and speed-up the integration of your code.

## Package Names

NeoEMF packages group classes per feature and not by layers. For example the package `fr.inria.atlanmod.neoemf.resource` contains both classes and interfaces related to EMF Resource management. We don't use sub-packages such as `impl`, `beans`, `exceptions`, etc.

Package names are defined by singular words. Since each package describes a feature, the name of the feature should be used as the name of package.

Backend-specific classes extending abstract classes of the `core` component are defined in a package with the same name as the `core` one. For example, the `MapDBURI` class is defined in the package  `fr.inria.atlanmod.neoemf.data.mapdb.util`, because it extends the class `PersistenceURI` defined in the package `fr.inria.atlanmod.neoemf.util`.

### New Features

You can replace the package prefix `fr.inria.atlanmod` with the one of your institution/organization if you [submit a pull request](How-To-Contribute) containing a new feature. If your pull request contains a backend implementation make sure the corresponding code is stored in its own folder following this pattern:

    /neoemf-data/<backend_implementation_name>/


## Class Names

Class names must be simple and self-describing.

Use the *Default* prefix for classes that are the only implementation of their interface. For example the class `DefaultPersistentResource` is the only implementation of the `PersistentResource` interface.

### Option subclasses

Classes implementing `PersistentResourceOptions`, `PersistentStoreOptions`, and `PersistenceOptions` should be suffixed with *Options*.

Classes implementing implementing `PersistenceOptionsBuilder` should be suffixed with *OptionsBuilder*.

### Data subclasses

Classes implementing `PersistenceBackend` and `PersistenceBackendFactory` should be suffixed with *PersistenceBackend* and *PersistenceBackendFactory*, respectively.

Classes implementing `PersistentStore` should be suffixed with *Store*. Note that if multiple stores are defined in the same package they can be prefixed with their main feature, such as `DirectWriteBlueprintsStore`
