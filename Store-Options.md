# Store Options

NeoEMF allows a fine customization of persistence backends and stores through the standard EMF `save` and `load` methods.
Core component provides generic store options, while backend-specific component provide additionnal store and database configuration.

Note that we differenciate Store Options and Database Options: the first ones are customization at NeoEMF level (application caches, logging ...), while the second ones are customization of the databases (size of the database cache, performance tunning ...).