## Backend Schemes

NeoEMF relies on EMF's URI schemes to understand which backend to instantiate from a given resource URI. This page summarizes the current supported schemes and their corresponding [PersistenceBackend implementation](https://atlanmod.github.io/NeoEMF/releases/latest/doc/fr/inria/atlanmod/neoemf/data/PersistenceBackend.html).

According to the NeoEMF [code conventions]() schemes are defined in dedicated PersistentURI subclasses. Note that URI schemes also start with the `neo` prefix to avoid name clashes. Please follow these guidelines if you want to [develop your own backend](Develop-Your-Own-Backend).

Scheme | Backend | PersistenceBackend Implementation
--- | --- | ---
neo-blueprints | Blueprints* | BlueprintsPersistenceBackend
neo-mapdb | MapDB | MapDBPersistenceBackend
neo-hbase | HBase | HBasePersistenceBackend
