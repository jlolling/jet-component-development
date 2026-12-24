<!-- translated from de/appendix-e-maven-plugin-reference.md, revision 2026-12-24 -->

# Appendix E: Maven plugin reference

Plugin: `de.cimt.talendcomp:cimt-talendcomp-maven-plugin`, version 5.0, goal `component`, bound to the phase `install`. Source and full documentation: [talendcomp_maven_plugins](https://github.com/jlolling/talendcomp_maven_plugins).

## Parameters

| Parameter | Default | Meaning |
|---|---|---|
| `componentName` | – (required) | Name of the component to assemble |
| `copyFromSourceBaseDir` | `${project.basedir}/src/main/components/` | Folder with the component sources |
| `componentBaseDir` | `${project.basedir}/target/components/` | Folder where the component is assembled |
| `studioUserComponentFolder` | – | Studio user component folder; the finished component is copied there. Best set through a property in `~/.m2/settings.xml` |
| `componentVersion` | `${project.version}` | Version written into `HEADER/@VERSION` |
| `componentReleaseDate` | build date | Release date written into `HEADER/@RELEASE_DATE` (`yyyyMMdd`) |
| `addReleaseLabel` | `true` | Add a label with version and build date to the advanced settings |
| `checkMessageProperties` | `true` | Fail if labels or `LONG_NAME` are missing in `_messages.properties` |
| `checkJetFiles` | `true` | Fail if `<%` and `%>` are unbalanced in a template |
| `noJars` | `false` | Add no jars and no `IMPORTS` (for components that rely on a sibling component carrying the libraries) |
| `jarExcludePattern` | – | Regular expression; matching jars are not added to this component |
| `excludeScopes` | `system,test,provided` | Dependency scopes that are not added. Add `runtime` to get the behaviour of plugin versions before 4.1 |
| `keepImports` | `false` | Keep existing `IMPORTS` instead of replacing them |
| `useTalendLibrariesMavenLocation` | `true` | `true`: `MVN` coordinates under groupId `org.talend.libraries` (old Studio versions); `false`: the real Maven coordinates (recommended since Talend 8) |
| `talendLibrariesGroupId` | `org.talend.libraries` | GroupId used when `useTalendLibrariesMavenLocation` is `true` |
| `talendLibrariesVersion` | `6.0.0` | Version used when `useTalendLibrariesMavenLocation` is `true` |
| `compDependencies` | – | Libraries needed at runtime that are registered in `IMPORTS` but not bundled with the component |

## Sample `pom.xml`

A project with one library and two components, where the second component uses the libraries of the first:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>de.example.talendcomp</groupId>
    <artifactId>example-talendcomp-mylib</artifactId>
    <version>1.0</version>

    <licenses>
        <license>
            <name>The Apache Software License, Version 2.0</name>
            <url>http://www.apache.org/licenses/LICENSE-2.0.txt</url>
        </license>
    </licenses>

    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <!-- runtime libraries: bundled with the component -->
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
            <version>2.17.2</version>
        </dependency>
        <!-- provided by the Talend job runtime: not bundled -->
        <dependency>
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-api</artifactId>
            <version>2.17.1</version>
            <scope>provided</scope>
        </dependency>
        <!-- tests: not bundled -->
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.13.2</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>io.github.jlolling</groupId>
            <artifactId>mock-talend-javajet</artifactId>
            <version>1.1</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.13.0</version>
                <configuration>
                    <release>17</release>
                </configuration>
            </plugin>
            <plugin>
                <groupId>de.cimt.talendcomp</groupId>
                <artifactId>cimt-talendcomp-maven-plugin</artifactId>
                <version>5.0</version>
                <configuration>
                    <studioUserComponentFolder>${custom_component_folder}</studioUserComponentFolder>
                    <useTalendLibrariesMavenLocation>false</useTalendLibrariesMavenLocation>
                </configuration>
                <executions>
                    <execution>
                        <id>tMyComponentOpen</id>
                        <goals>
                            <goal>component</goal>
                        </goals>
                        <configuration>
                            <componentName>tMyComponentOpen</componentName>
                        </configuration>
                    </execution>
                    <execution>
                        <id>tMyComponentInput</id>
                        <goals>
                            <goal>component</goal>
                        </goals>
                        <configuration>
                            <componentName>tMyComponentInput</componentName>
                            <noJars>true</noJars>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

The property `custom_component_folder` is defined in `~/.m2/settings.xml` (see [8.4](08-build-tests-maven.md#84-the-component-maven-plugin)).

## Build output

A typical log of one execution:

```
[INFO] --- cimt-talendcomp-maven-plugin:5.0:component (tSQLScriptParser) ---
[INFO] ############ Setup component: tSQLScriptParser ...
[INFO] Check dependencies and collect artifact jar files...
[INFO] Clean target and copy resources from source base dir ...
[INFO] Read component XML configuration...
[INFO] Remove previous jars from component...
[INFO] Copy jars into component...
[INFO] Process component XML configuration...
[INFO]     setup imports removing existing values ...
[INFO]     setup release and version info...
[INFO] Write back component XML configuration...
[INFO] Check message properties...
[INFO] Check JET files from component dir ...
[INFO] Copy component files to studio custom component dir ...
[INFO] Finished.
```

---

Back to [contents](README.md)
