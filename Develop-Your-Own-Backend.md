**Note: this page is under construction and will be finished in a few days**

In this tutorial we detail how it is possible to extend NeoEMF with a custom backend implementation. We define a simple mapping that serializes EMF models into Java Collections, and we show how it can be integrated in NeoEMF and used by end users.

The complete code related to this tutorial is available [online]() and as a ready to import Eclipse example project.

## Step1 - Project Creation

The first step before starting to implement your own backend connector is to clone the NeoEMF repository:

    git clone -b master --single-branch  https://github.com/atlanmod/NeoEMF.git

Warning: we recommand to use the command above instead of the classical `git clone`, because developement and `gh-pages` branches are heavy and not required.

Once your local repository has been clones you can create a local branch that will be used later to submit a pull request:

    git checkout -b my_backend

Now you have everything setup to start implementing your own backend connector!

## Step2 - A Little Touch of Maven

NeoEMF is designed around a modular architecture based on two main components:
* The **core** framework containing the main features of the framework. Users typically access NeoEMF through the core API
* The **data** components containing backend related implementations, such as dedicated URI schemes, EMF to backend connectors etc

This architecture allows to have a clear separation between shared code and backend specific code. Supported backends are developped as independent maven projects that extends neoemf-data.

To start our new implementation we create a new folder `java-collection` that will contain all the code related to our Java Collection based model mapping. Then create a new maven project using the following command or your IDE maven environment:

    mvn archetype:generate -DgroupId=fr.inria.atlanmod.neoemf -DartifactId=neoemf-data-java-collection -DinteractiveMode=false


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
          <Bundle-Activator>
            fr.inria.atlanmod.neoemf.data.java.collection.Activator
          </Bundle-Activator>
          <Bundle-ActivationPolicy>lazy</Bundle-ActivationPolicy>
        </instructions>
      </configuration>
    </plugin>
  </plugins>
</build>
[...]
```

This `pom` specifies that the `neoemf-data-java-collection` project is a sub-project of `neoemf-data`, inheriting all its dependencies. All the backend implementations have a similar root `pom` file.

The **dependencies** section of the `pom` file contains a single dependency to NeoEMF *core* component. It is used to extend core component behavior with *java-collection* specific behavior.

The **build** section of the `pom` file tells maven to generate an Eclipse bundle, and sets the generated *MANIFEST* information such as the bundle name, the exported packages, and the other bundles that are required to use the generated one.    


### Step1 - A new URI Scheme

Every database used in NeoEMF is associated to a dedicated URI scheme. This allows the framework to understand from a given Resource URI which connector should be used to access the model. For example, if the provided URI is `neo-blueprints:/path/to/my/resource/resource.graphdb` the framework parses the scheme `neo-blueprints` and associate the provided folder `resource.graphdb` to the Blueprints backend.

Note that NeoEMF URI schemes are prefixed with `neo` to avoid clashes.

Warning: Make sure the URI scheme you defined for your own backend implementation doesn't override an existing one!

```java
public class JavaCollectionURI extends PersistenceURI {

    @Nonnull
    public static final String SCHEME = "neo-java-collection";

    protected JavaCollectionURI(URI internalUri) {
        super(internalUri);
    }

    @Nonnull
    public static URI createFileURI(@Nonnull File file) {
        checkNotNull(file);
        return PersistenceURI.createFileURI(file, SCHEME);
    }

}
```



### Step2 - Persistence Backend and PersistenceBackend Factory

JavaCollectionPersistenceBackend
```java
public class JavaCollectionPersistenceBackend extends AbstractPersistenceBackend {

    /**
     * The literal description of this back-end.
     */
    public static final String NAME = "java-collection";

    private Map<FeatureKey, Object> featuresMap;

    protected JavaCollectionPersistenceBackend() {
        featuresMap = new HashMap<>();
    }

    @Override
    public boolean isClosed() {
        return false;
    }

    @Override
    public void close() {
    }

    @Override
    public void save() {
    }

    public void storeValue(FeatureKey key, Object value) {
        featuresMap.put(key, value);
    }

    public Object getValue(FeatureKey key) {
        return featuresMap.get(key);
    }

}
```

JavaCollectionPersistenceBackendFactory
```java
public final class JavaCollectionPersistenceBackendFactory extends AbstractPersistenceBackendFactory {

    /**
     * The literal description of the factory.
     */
    public static final String NAME = JavaCollectionPersistenceBackend.NAME;

    /**
     * Constructs a new {@code BlueprintsPersistenceBackendFactory}.
     */
    private JavaCollectionPersistenceBackendFactory() {
    }

    /**
     * Returns the instance of this class.
     *
     * @return the instance of this class
     */
    @Nonnull
    public static PersistenceBackendFactory getInstance() {
        return Holder.INSTANCE;
    }

    @Override
    public String getName() {
        return NAME;
    }

    @Override
    protected PersistentStore createSpecificPersistentStore(PersistentResource resource, PersistenceBackend backend, Map<?, ?> options) throws InvalidDataStoreException {
        return new DirectWriteJavaCollectionStore(resource, backend);
    }

    @Override
    public JavaCollectionPersistenceBackend createPersistentBackend(File directory, Map<?, ?> options) throws InvalidDataStoreException {
        return new JavaCollectionPersistenceBackend();
    }

    @Override
    public PersistentStore createTransientStore(PersistentResource resource, PersistenceBackend backend) {
        return new DirectWriteJavaCollectionStore(resource, backend);
    }

    @Override
    public PersistenceBackend createTransientBackend() {
        return new JavaCollectionPersistenceBackend();
    }

    /**
     * The initialization-on-demand holder of the singleton of this class.
     */
    private static class Holder {

        /**
         * The instance of the outer class.
         */
        private static final PersistenceBackendFactory INSTANCE = new JavaCollectionPersistenceBackendFactory();
    }
}
```

### Step3 - Low level data store

Extends AbstractDirectWriteStore, provides a set of methods that have to be implemented to store model elements.

```java
@Override
protected Object getAttribute(PersistentEObject object, EAttribute attribute, int index) {
    Object storedAttribute = backend.getValue(FeatureKey.from(object, attribute));
    if(attribute.isMany()) {
        Object[] array = (Object[])storedAttribute;
        return EcoreUtil.createFromString(attribute.getEAttributeType(), array[index].toString());
    }
    else {
        return EcoreUtil.createFromString(attribute.getEAttributeType(), storedAttribute.toString());
    }
}

@Override
protected Object getReference(PersistentEObject object, EReference reference, int index) {
    Object storedReference = backend.getValue(FeatureKey.from(object, reference));
    if(reference.isMany()) {
        Object[] array = (Object[])storedReference;
        return eObject((Id)array[index]);
    }
    else {
        return eObject((Id)storedReference);
    }
}
```

### Step4 - Test

```java
PersistenceBackendFactoryRegistry.register(JavaCollectionURI.SCHEME, JavaCollectionPersistenceBackendFactory.getInstance());
ResourceSet rSet = new ResourceSetImpl();
rSet.getResourceFactoryRegistry().getProtocolToFactoryMap().put(JavaCollectionURI.SCHEME, PersistentResourceFactory.getInstance());

Resource javaCollectionResource = rSet.createResource(JavaCollectionURI.createFileURI(new File("myModel.javacollection")));

javaCollectionResource.load(Collections.emptyMap());

javaCollectionResource.getContents()
[...]
```

### Step5 - Pull request!

Set the new project as a sub module of neoemf data
