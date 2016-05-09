# Code generation from Maven

>Xcore is an extended concrete syntax for Ecore that, in combination with [Xbase](https://www.eclipse.org/Xtext/#xbase), transforms it into a fully fledged programming language with high quality tools reminiscent of the Java Development Tools.
>You can use it not only to specify the structure of your model, but also the behavior of your operations and derived features as well as the conversion logic of your data types.
>It eliminates the dividing line between modeling and programming, combining the advantages of each.
>All this is supported for both generated and dynamic [EMF](https://www.eclipse.org/modeling/emf/) models.
>
>-- <cite>[Xcore official website](https://wiki.eclipse.org/Xcore)</cite>

## Create or update existing models
To use the code generation from Maven, you need to create an Xcore model. There is two way to do that :
- Directly [create an Xcore model](https://wiki.eclipse.org/Xcore#Creating_an_Xcore_model).
- Create or edit existing Ecore or GenModel files, then [generate an Xcore model](https://wiki.eclipse.org/Xcore#Converting_a_GenModel_to_an_Xcore_Model) from them. You can easily convert an existing Ecore model to a Xcore model, and vice versa.

See all procedures on the [Xcore official website](https://wiki.eclipse.org/Xcore).

**WARNING** :
When you generate an Xcore model, `pluginID` and `pluginKey` parameters are added to the `@GenModel` annotation in Xcore header.
**You must remove these parameters**, otherwise an `IOException` will be thrown during the build : they identify Eclipse plugins files which are not usefull for code generation.


## Create a project using Xcore code generation

### Properties
These properties are used on this wiki.

```xml
<properties>
    ...
    <generated-sources.location>${project.basedir}/src/main/java-gen/</generated-sources.location>
    <models.location>${project.basedir}/src/main/resources</models.location>
    <source-target.version>1.7</source-target.version>
    ...
</properties>
```

### Dependencies
You need to ensure that all dependencies used in your Xcore file are presents in the `pom.xml`.

For a simple Xcore generated file, you need just one reference to ensure that `@Ecore` and `@GenModel` annotations are well known by compiler.

```xml
<dependency>
    <groupId>org.eclipse.emf</groupId>
    <artifactId>org.eclipse.emf.ecore.xcore.lib</artifactId>
</dependency>
```

### Plugins

When you create a new project that need code generation, you need to add some plugins in your `pom.xml`

1) Cleaning the previously generated code
```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-clean-plugin</artifactId>
    <configuration>
        <filesets>
            <fileset>
                <directory>${generated-sources.location}</directory>
            </fileset>
        </filesets>
    </configuration>
</plugin>
```

2) Code generation from Xcore model

   _Some plugin dependencies may be added according to your Xcore model_
```xml
<plugin>
    <groupId>org.eclipse.xtext</groupId>
    <artifactId>xtext-maven-plugin</artifactId>
    <executions>
        <execution>
            <phase>generate-sources</phase>
            <goals>
                <goal>generate</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <languages>
            <language>
                <setup>org.eclipse.xtext.ecore.EcoreSupport</setup>
            </language>
            <language>
                <setup>org.eclipse.emf.codegen.ecore.xtext.GenModelSupport</setup>
            </language>
            <language>
                <setup>org.eclipse.emf.ecore.xcore.XcoreStandaloneSetup</setup>
                <outputConfigurations>
                    <outputConfiguration>
                        <outputDirectory>${generated-sources.location}</outputDirectory>
                    </outputConfiguration>
                </outputConfigurations>
            </language>
        </languages>
        <sourceRoots>
            <root>${models.location}</root>
        </sourceRoots>
    </configuration>
    <dependencies>
        <dependency>
            <groupId>org.eclipse.text</groupId>
            <artifactId>org.eclipse.text</artifactId>
        </dependency>
        <dependency>
            <groupId>org.eclipse.emf</groupId>
            <artifactId>org.eclipse.emf.codegen.ecore.xtext</artifactId>
        </dependency>
        <dependency>
            <groupId>org.eclipse.emf</groupId>
            <artifactId>org.eclipse.emf.ecore.xcore</artifactId>
        </dependency>
        <dependency>
            <groupId>org.eclipse.emf</groupId>
            <artifactId>org.eclipse.emf.ecore.xcore.lib</artifactId>
        </dependency>
    </dependencies>
</plugin>
```

3) Adding the generated code to the build path
```xml
<plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>build-helper-maven-plugin</artifactId>
    <executions>
        <execution>
            <id>add-source</id>
            <phase>generate-sources</phase>
            <goals>
                <goal>add-source</goal>
            </goals>
            <configuration>
                <sources>
                    <source>${generated-sources.location}</source>
                </sources>
            </configuration>
        </execution>
    </executions>
</plugin>
```

4) Building the generated code
```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <source>${source-target.version}</source>
        <target>${source-target.version}</target>
    </configuration>
</plugin>
```