## NeoEMF Tutorial

The goal of this tutorial is to present NeoEMF through a simple example. You can download a zipped version of the project <a href="http://neoemf.com/static/neoemf_tutorial.zip" target="_blank">here</a>, or import it in your Eclipse workspace using the `File->New->Example->NeoEMF->NeoEMF Tutorial Project` menu.

## Introduction

In this tutorial you will create a persistent EMF resource using the Neo4j database as a backend. To do so, you will define a simple Ecore model, create instances of this model and then store these instances in the persistent EMF resource.

### Audience

This tutorial is designed for the Eclipse Modeling Framework ([EMF](https://eclipse.org/modeling/emf/)) users with a need to handle large-scale models in Java programs.

 This tutorial will bring at intermediate level of expertise, where you will be able to use the [Neo4j](https://neo4j.com) graph database to store EMF models. From this level, you can take yourself at higher level of expertise, understanding how to use NeoEMF with different databases.

### Prerequisites

Before proceeding with this tutorial you should have a good understanding of EMF. If you need more information about EMF, please follow the tutorial available [here](http://eclipsesource.com/blogs/tutorials/emf-tutorial/).

A basic understanding of Eclipse IDE is also required because the examples have been compiled using Eclipse IDE.

There is no need to understand Neo4j not graph databases to follow this tutorial. However, a basic understanding of Neo4j may help you to manipulate your models directly from the database.

### Installing NeoEMF

NeoEMF is available as an Eclipse plugin. Install it by choosing *Help → Install New Software…*. You will need to add the following software site:

https://atlanmod.github.io/NeoEMF/releases/latest/plugin/

Select and install all items.

### Installing Emfatic

Emfatic will be used as a text editor to create a simple Ecore model. It is also available as an Eclipse plugin.  Install it by choosing *Help → Install New Software…*. You will also need to add the following software site:

[http://download.eclipse.org/emfatic/update](http://download.eclipse.org/emfatic/update)

Select and install all items.

## Creating a new EMF Project

Now create a new EMF project by choosing *File → New → Project…* from the main menu. The dialog offers a couple of different project types. Select *Empty EMF Project* from the category *Eclipse Modeling Framework* and continue via *Next*.

![](http://www.neoemf.com/static/img/tutorial/NewEMFProject.png)

Feel free to use any name for youy project ("NeoEMF Tutorial" would be great), and finish the wizard.

### Creating a Simple Ecore Model

To create and save an EMF resource, you first need an ECore Model. There are several ways to create an Ecore Model, here we use [EMFatic](https://www.eclipse.org/emfatic/), a textual syntax for ECore models.

From the main menu, choose *File→ New → Other…* and select *Emfatic file* from the category *Example EMF Creation Wizard*. Name your file "graph.emf".

Edit your file to create a simple model specifying a simple graph structure, containing Edges and Vertices, and described below:

```java
@namespace(uri="http://atlanmod.neoemf.tutorial", prefix="graph")
package graph;

class Graph {
	val Vertice[*] vertices;
	val Edge[*] edges;
}

class Vertice {
	attr String label;
}

class Edge {
	ref Vertice from;
	ref Vertice to;
}
```

An alternative textual syntax to create an Ecore Model is [OclInEcore](https://wiki.eclipse.org/OCL/OCLinEcore), which is quite similar to EMFatic.

### Creating an Ecore File

Once the Emfatic file is ready, you need to generate a *.ecore* file. From the contextual menu (righ-click on the *graph.emf* file), choose *Generate Ecore Model*.



![](http://www.neoemf.com/static/img/tutorial/GenerateEcoreModel.png)

### Creating an EMF Generator Model

Now create a new EMF Generator Model by choosing *File → New → Other…* from the main menu. The dialog offers a couple of different wizards. Select *EMF Generator Model* from the category *Eclipse Modeling Framework* and continue via *Next*.

![](http://www.neoemf.com/static/img/tutorial/NewEMFGeneratorModel.png)

## Migrating the Generator Model

After generating the `graph.genmodel` file, you need to migrate it to NeoEMF. From the contextual menu, choose *NeoEMF → Migrate EMF Generator Model*.

![](http://www.neoemf.com/static/img/tutorial/MigrateEMFGeneratorModel.png)

The migration will modify several properties in the `graph.genmodel` file. Basically, it will set the root Class and the root Interface of EMF Classes and Interfaces to use the NeoEMF persistent implementations.

![](http://www.neoemf.com/static/img/tutorial/NeoEMFMigrator.png)

### Generating EMF Model Code

After generating the `graph.genmodel` file, you will be able to generate the Java underlying code for this model. Select *Generate Model Code* from the Project Explorer contextual menu (right click the `graph.genmodel` file)

![](http://www.neoemf.com/static/img/tutorial/GenerateModelCode.png)

The generation will add three new packages to your project. If you are familiar to the EMF generated code, you can browse the generated code to observe the differences between the defaut generated code and the NeoEMF one.

![](http://www.neoemf.com/static/img/tutorial/AfterCodeGeneration.png)

## Creating a new Neo4j EMF resource

Once the Ecore model is ready, we can create instances of this model and store them in a NeoEMF persistent resource.

Since NeoEMF can use different backends,  you first need to register a persistence backend factory, which is responsible of the creation of the persistence backend that is in charge of the model storage.

Write down the following line to use the Neo4j database under the Blueprints API:

```java
PersistenceBackendFactoryRegistry.register(BlueprintsURI.SCHEME,
                      BlueprintsPersistenceBackendFactory.getInstance());
```



**Registering the Persistent Resource Factory**

As for regular EMF initialization, you need to register a `ResourceFactory` implementation in the resource set specifying the URI protocol. This is done in two steps:

1. Create a new `ResourceSet`.
2. Register a `ResourceFactory`with the corresponding URI protocol.

In NeoEMF, each backend implementation provides a subclass of URI to ease protocol definition. Note that the associated `PersistentResourceFactory` and the created `PersistentResource` do not depend on the selected backend.

```java
ResourceSet resSet = new ResourceSetImpl();
resSet.getResourceFactoryRegistry().getProtocolToFactoryMap().put(BlueprintsURI.SCHEME, PersistentResourceFactory.getInstance());
```

**Creating a resource**

Creating a resource in NeoEMF is similar to standard EMF.  Write down the following line to create a resource named "models/myGraph.graphdb" in your current Eclipse project.

```java
Resource resource = resSet.createResource(BlueprintsURI.createFileURI(new File("models/myGraph.graphdb")));
```

**Populating the resource**

Now, write a simple code to create instances of the Graph model and to save the resource:

```java
GraphFactory factory = GraphFactory.eINSTANCE;
Graph graph = factory.createGraph();
for (int i = 0; i < 100; i++) {
	Vertice v1 = factory.createVertice();
	v1.setLabel("Vertice " + i + "a");
	Vertice v2 = factory.createVertice();
	v2.setLabel("Vertice " + i + "b");
	Edge e = factory.createEdge();
	e.setFrom(v1);
	e.setTo(v2);
	graph.getEdges().add(e);
	graph.getVertices().add(v1);
	graph.getVertices().add(v2);
}
resource.getContents().add(graph);
resource.save(BlueprintsNeo4jOptionBuilder.newBuilder().asMap());
```



**Reading the resource**

```java
resource.load(BlueprintsNeo4jOptionBuilder.newBuilder().asMap());
Graph graph = (Graph) resource.getContents().get(0);
for (Edge each : graph.getEdges()) {
	System.out.println(each.getFrom().getLabel() + "--->" + each.getTo().getLabel());
}
```



## Creating EMF Resources on a MapDB Database

The process for registering a MapDB persistence backend is similar the one presented above.

Write down the following code to create a persistent EMF resource using MapDB:

```java
PersistenceBackendFactoryRegistry.register(MapDbURI.SCHEME,
                                           MapDbPersistenceBackendFactory.getInstance());

resSet.getResourceFactoryRegistry().getProtocolToFactoryMap()
  .put(MapDbURI.SCHEME,PersistentResourceFactory.getInstance());
Resource mapResource = resSet.createResource(MapDbURI
 .createFileURI(new File("models/myGraph.madb")));
```

First, an instance of the MapDB factory is registered in NeoEMF.  Then, NeoEMF factory is registered in the EMF Resource Set. Finally, a resource named "myGraph.mapdb" is created in folder "models" of the current Eclipse project.

## Conclusion

In this tutorial, you have learned how to create a persistent EMF resource with NeoEMF and how to store this resource in a Neo4j database.
