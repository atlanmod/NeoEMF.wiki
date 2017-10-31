Create Your Own Backend
=======================

In this tutorial we detail how it is possible to extend NeoEMF with a custom backend implementation.
We define a simple mapping that serializes EMF models into Java Collections, and we show how it can be integrated in NeoEMF and used by end users.

**NOTE:**
This tutorial is regularly updated to provide more details on how to integrate a new backend in NeoEMF.


## Step 1 - Project Creation

The first step before starting to implement your own backend connector is to clone the NeoEMF repository:

```bash
git clone -b master --single-branch  https://github.com/atlanmod/NeoEMF.git
```

**WARNING:**
We recommand to use the command above instead of the classical `git clone`, because developement and `gh-pages` branches are heavy and not required.

Once your local repository has been clones you can create a local branch that will be used later to submit a pull request:

```bash
git checkout -b my_backend
```

Now you have everything setup to start implementing your own backend connector!


## Step 2 - A Little Touch of Maven

NeoEMF is designed around a modular architecture based on two main components:
*   The **core** framework containing the main features of the framework.
    Users typically access NeoEMF through the core API
*   The **data** components containing backend related implementations, such as dedicated URI schemes, EMF to backend connectors, etc.

This architecture allows to have a clear separation between shared code and backend specific code.
Supported backends are developped as independent Maven projects that extends `neoemf-data`.

To start our new implementation we create a new folder `java-collection` that will contain all the code related to our Java Collection based model mapping.
Then create a new maven project using the following command or your IDE maven environment:

```bash
mvn archetype:generate -DgroupId=fr.inria.atlanmod.neoemf -DartifactId=neoemf-data-java-collection -DinteractiveMode=false
```

Then update the created `pom` file with the following information:

```xml
[...]
<parent>
  <groupId>fr.inria.atlanmod.neoemf</groupId>
  <artifactId>neoemf-data</artifactId>
  <version>1.0.2-SNAPSHOT</version>
</parent>

<artifactId>neoemf-data-java-collection</artifactId>

<packaging>bundle</packaging>

<name>NeoEMF Data Java Collection</name>
<description>An in-memory backend using Java Collections to represent models</description>

<dependencies>
  <dependency>
    <groupId>fr.inria.atlanmod.neoemf</groupId>
    <artifactId>neoemf-core</artifactId>
    <version>${project.version}</version>
  </dependency>
</dependencies>

<build>
  <plugins>
    <plugin>
      <groupId>org.apache.felix</groupId>
      <artifactId>maven-bundle-plugin</artifactId>
      <configuration>
        <instructions>
          <Bundle-SymbolicName>
            ${project.groupId}.data.java.collection
          </Bundle-SymbolicName>
          <Export-Package>
            fr.inria.atlanmod.neoemf.data.java.collection.*
          </Export-Package>
          <_exportcontents>

          </_exportcontents>
          <Require-Bundle>
            ${project.groupId}.core
          </Require-Bundle>
          <Bundle-ActivationPolicy>lazy</Bundle-ActivationPolicy>
        </instructions>
      </configuration>
    </plugin>
  </plugins>
</build>
[...]
```

This `pom` specifies that the `neoemf-data-java-collection` project is a sub-project of `neoemf-data`, inheriting all its dependencies.
All the backend implementations have a similar root `pom` file.

The **dependencies** section of the `pom` file contains a single dependency to NeoEMF *core* component.
It is used to extend core component behavior with *java-collection* specific behavior.

The **build** section of the `pom` file tells maven to generate an Eclipse bundle, and sets the generated *MANIFEST* information such as the bundle name, the exported packages, and the other bundles that are required to use the generated one.


## Step 3 - Project Structure

Every modules respects a simple structure to organize the different classes:

Under the package `fr.inria.atlanmod.neoemf.data.<name>`, or whatever, we find 2 packages:
-   `config`: that contains the implementation of `Config`, used to configure the database
-   `util`:   that contains the implementation of `UriBuilder`, used to identify and locate the database

The `BackendFactory` and `Backend` implementations should be at the root of this package.


## Step 4 - URI Scheme

Every database used in NeoEMF is associated to a dedicated URI scheme.
This allows the framework to understand from a given resource URI which connector should be used to access the model.

**Example:** If the provided URI is `neo-blueprints:/path/to/my/resource/resource.graphdb` the framework parses the scheme `neo-blueprints` and associate the provided folder `resource.graphdb` to the Blueprints backend.

The URI scheme is automatically created according the name of the bound `BackendFactory`, identified by the `@FactoryBinding` annotation.
But you can also use a custom URI scheme by using the parameterized constructor of `AbstractUriBuilder`.

By default, URI schemes are prefixed with `neo` to avoid clashes, followed by the `BackendFactory#name()` of the bound `BackendFactory`.
The code below shows the class `JavaCollectionUri` that extends the core class `AbstractUriBuilder`.

The `AbstractUriBuilder` class defines all methods related to `URI` creation, you don't need to re-implement these methods.
It uses `supportsFile()` and `supportsServer` to ensure that the created `URI` is supported by the `BackendFactory`.

Each implementation **must** have a static method named `builder()`, used to create a new instance.
This method is used by the binding engine to create a new instance from a given URI scheme.

```java
@FactoryBinding(JavaCollectionBackendFactory.class)
public class JavaCollectionUri extends AbstractUriBuilder {

  /**
   * Constructs a new {@code JavaCollectionUri}.
   */
  protected JavaCollectionURI() {
  }

  /**
   * Creates a new {@link UriBuilder} with the pre-configured scheme.
   *
   * @return a new builder
   */
  @Nonnull
  public static UriBuilder builder() {
    return new JavaCollectionURI();
  }

  @Override
  protected boolean supportsFile() {
    return true;
  }

  @Override
  protected boolean supportsServer() {
    return false;
  }
}
```


## Step 5 - Configuration

Each implementation **must** have a static method named `newConfig()`, used to create a new instance.
This method is used by the binding engine to create a new instance from a given URI scheme.

```java
@FactoryBinding(JavaCollectionBackendFactory.class)
public class JavaCollectionConfig extends BaseConfig<JavaCollectionConfig> {

  /**
   * Constructs a new {@code JavaCollectionConfig}.
   */
  protected JavaCollectionConfig() {
    // Initialize the default values of this configuration
    withDefault();
  }

  /**
   * Constructs a new {@code JavaCollectionConfig} instance with default settings.
   *
   * @return a new configuration
   */
  @Nonnull
  public static JavaCollectionConfig newConfig() {
    return new JavaCollectionConfig();
  }

  /**
    * Defines the default mapping to use for the created {@link JavaCollectionBackend}.
    *
    * @return this configuration (for chaining)
    */
  @Nonnull
  protected JavaCollectionConfig withDefault() {
    // Because the mapping is a read-only option, always use `#setMappingWithCheck(***, false)` to avoid conflicts
    return setMappingWithCheck("fr.inria.atlanmod.neoemf.data.<name>.DefaultJavaCollectionBackend", false);
  }

  // Add other mappings (withLists, withMaps,...)
  // [...]

  @Nonnull
  @Override
  protected Predicate<String> isPersistentKey() {
    // Add some keys that have to be saved in a configuration file
    return super.isPersistentKey().or(s -> /* Check the configuration key */);
  }

  @Nonnull
  @Override
  protected Predicate<String> isReadOnlyKey() {
    // Add some keys that cannot be changed after their first definition
    return super.isReadOnlyKey().or(s -> /* Check the configuration key */);
  }

  // Add custom options (addNativeOption,...)
  // Several methods are available in `BaseConfig` to easily add options
  // [...]
}
```


## Step 6 - Data Mapping

Once the new `URI` and the configuration classes are integrated in the backend implementation we define two classes that extends respectively `Backend` and `BackendFactory`.
The first one defines the backend methods that can be used by the model stores to access and manipulate the model.
The second class allows to associate the new `URI` scheme to a factory that can create java-collection based backends and stores.

### The backend and its mapping(s)

Creates the base interface of your module.
For now, it only contains some methods to define the nature of your backend.

```java
public interface JavaCollectionBackend extends Backend {

    @Override
    default boolean isPersistent() {
        // Is your backend persistent ?
    }

    @Override
    default boolean isDistributed() {
        // Is your backend distributed ?
    }
}
```

If your backend can have several mappings, we recommend to create an abstract class to handle common methods (save, close, copy...)

```java
abstract class AbstractJavaCollectionBackend extends AbstractBackend implements BlueprintsBackend {

    /**
     * Constructs a new {@code AbstractJavaCollectionBackend}.
     */
    protected AbstractJavaCollectionBackend() {
      // Initialize this backend
    }

    @Override
    public void save() {
        // Save the last modifications
    }

    @Override
    protected void innerClose() {
        // Cleanly close the database and release all associated resources
    }

    @Override
    protected void innerCopyTo(DataMapper target) {
      // This method is called only when `this.getClass() == target.getClass()`
      AbstractJavaCollectionBackend to = AbstractJavaCollectionBackend.class.cast(target);

      // Copy the database of this backend to the database of the target
    }
}
```

Creates the data mapping, used to map key/values in database calls.

```java
public class DefaultJavaCollectionBackend extends AbstractJavaCollectionBackend {

  /**
   * Constructs a new {@code DefaultJavaCollectionBackend}.
   */
  protected DefaultJavaCollectionBackend() {
    super();

    // Initialize more
  }

  // Implements all methods
  // [...]
}
```

### The factory

Each implementation **must** have a static method named `getInstance()`, used to create a new instance.
This method is used by the binding engine to create a new instance.

```java
public final class JavaCollectionBackendFactory extends AbstractPersistenceBackendFactory {

  /**
   * The literal description of the factory.
   */
  public static final String NAME = "java-collection";

  /**
   * Constructs a new {@code JavaCollectionBackendFactory}.
   */
  protected JavaCollectionBackendFactory() {
  }

  /**
   * Returns the instance of this class.
   *
   * @return the instance of this class
   */
  @Nonnull
  public static BackendFactory getInstance() {
    return Holder.INSTANCE;
  }

  @Override
  public String name() {
    return NAME;
  }

  @Override
  public Backend createBackend(URI uri, ImmutableConfig baseConfig) {
    // The `uri` can be used to locate the database, it corresponds to the `Resource#getUri()`
    // The `baseConfig` contains all options defined when using `Resource#load()` or `Resource#save()`

    JavaCollectionBackend backend;

    try {
      // Converts the `uri` to a file-based path
      Path baseDirectory = Paths.get(uri.toFileString());

      // Merge and check conflicts between the two configurations
      ImmutableConfig mergedConfig = Config.load(baseDirectory)
        .orElseGet(JavaCollectionConfig::newConfig)
        .merge(baseConfig);

      // Retrieve the mapping
      String mapping = baseConfig.getMapping();

      // Is the read-only mode has been configured ?
      boolean isReadOnly = mergedConfig.isReadOnly();

      // Initialize the database
      // [...]

      // Create the mapping on top of the created database with its arguments
      backend = createMapper(mapping, new ConfigValue<>(arg1, Arg1Class.class), ...);

      // Save the configuration to ensure the compatibility in future calls
      // It is also used when loading a resource from EMF
      mergedConfig.save(baseDirectory);
    }
    catch (Exception e) {
      throw new InvalidBackendException("Unable to create the JavaCollection database", e);
    }

    return backend;
  }

  /**
   * The initialization-on-demand holder of the singleton of this class.
   */
  @Static
  private static final class Holder {

    /**
     * The instance of the outer class.
     */
    static final BackendFactory INSTANCE = new JavaCollectionBackendFactory();
  }
}
```


## Step 7 - First Test

You can test your new backend by creating a NeoEMF resource using the classes we defined before.
The code below registers the persistence backend factory we created before and associates it to the `URI` scheme we have defined.
The `JavaCollectionURI` is used to create a new resource, that uses the defined backend and data store.

You can then test your implementation by adding elements, save, load, and traverse a resource.

```java
ImmutableConfig config = JavaCollectionConfig.newConfig();
URI uri = JavaCollectionUri.builder().fromFile(***);

ResourceSet resourceSet = new ResourceSetImpl();

Resource resource = resourceSet.createResource(uri);
resource.load(config.asMap());

resource.getContents()
[...]

resource.save(config.asMap());
resource.unload();
```


## Step 8 - Include in Tests Chain

### The test context

All tests are based in a context, which is a simple class that defines the behavior of your module.

```java
public abstract class JavaCollectionContext extends AbstractContext {

    /**
     * Creates a new {@code JavaCollectionContext} with a mapping with indices.
     *
     * @return a new context.
     */
    @Nonnull
    public static Context getDefault() {
        return new JavaCollectionContext() {
            @Nonnull
            @Override
            public Config config() {
                return JavaCollectionConfig.newConfig();
            }
        };
    }

    @Nonnull
    @Override
    public String name() {
        return "JavaCollection";
    }

    @Nonnull
    @Override
    public BackendFactory factory() {
        return JavaCollectionBackendFactory.getInstance();
    }

    // Re-implement default methods if necessary
    // [...]
}
```

### In unit tests

Then create unit tests.

```java
class JavaCollectionUriTest extends AbstractUriTest {

    @Nonnull
    @Override
    protected Context context() {
        return JavaCollectionContext.getDefault();
    }
}
```

```java
class JavaCollectionFactoryTest extends AbstractBackendFactoryTest {

    @Nonnull
    @Override
    protected Context context() {
        return JavaCollectionContext.getDefault();
    }

    @Test
    public void testCreateDefaultBackend() throws IOException {
        ImmutableConfig config = JavaCollectionConfing.newConfig();

        try (Backend backend = context().factory().createBackend(context().createUri(currentTempFile()), config)) {
            assertThat(backend).isInstanceOf(DefaultJavaCollectionBackend.class);
        }
    }

    @Override
    public void testCopyBackend() throws IOException {
        ImmutableConfig config = BlueprintsTinkerConfig.newConfig();

        File file = currentTempFile();
        try (Backend transientBackend = InMemoryBackendFactory.getInstance().createBackend(InMemoryUri.builder().fromFile(file), InMemoryConfig.newConfig())) {
            try (Backend persistentBackend = context().factory().createBackend(context().createUri(file), config)) {
                assertThat(persistentBackend).isInstanceOf(DefaultJavaCollectionBackend.class);

                transientBackend.copyTo(persistentBackend);

                // The copied content is tested in integration tests
            }
        }
    }
}
```

```java
class DefaultJavaCollectionBackendTest extends AbstractPersistenceMapperTest {

    @Nonnull
    @Override
    protected Context context() {
        return JavaCollectionContext.getDefault();
    }
}
```

### In integration tests

Defines the dependencies in the `neoemf-tests` module, by including the default module, and its `test-jar` type.

And simply add the `JavaCollectionContext` in `ContextProvider#allContexts`.


## Step 9 - Pull request!

Once your new implementation is ready and tested you can submit it in a pull request to push it in the next release of the tool!
Integrating new backends to NeoEMF is designed to be easy, and the pushed code will benefit of the future release improvements.
