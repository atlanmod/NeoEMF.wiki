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
    [...]

This `pom` specifies that the `neoemf-data-java-collection` project is a sub-project of `neoemf-data`, inheriting all its dependencies. All the backend implementations have a similar root `pom` file.


### Step1 - A new URI Scheme

Every database used in NeoEMF is associated to a dedicated URI scheme. This allows the framework to understand from a given Resource URI which connector should be used to access the model. For example, if the provided URI is `neo-blueprints:/path/to/my/resource/resource.graphdb` the framework parses the scheme `neo-blueprints` and associate the provided folder `resource.graphdb` to the Blueprints backend.

Note that NeoEMF URI schemes are prefixed with `neo` to avoid clashes.

Warning: Make sure the URI scheme you defined for your own backend implementation doesn't override an existing one!



### Step2 - Persistence Backend and PersistenceBackend Factory

### Step3 - Low level data store

### Step4 - Test

### Step5 - Pull request!

Set the new project as a sub module of neoemf data
