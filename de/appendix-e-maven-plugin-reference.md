# Anhang E: Referenz des Maven-Plugins

Plugin: `de.cimt.talendcomp:cimt-talendcomp-maven-plugin`, Version 5.0, Goal `component`, gebunden an die Phase `install`. Quellen und vollständige Dokumentation: [talendcomp_maven_plugins](https://github.com/jlolling/talendcomp_maven_plugins).

## Parameter

| Parameter | Vorgabe | Bedeutung |
|---|---|---|
| `componentName` | – (Pflicht) | Name der zusammenzustellenden Komponente |
| `copyFromSourceBaseDir` | `${project.basedir}/src/main/components/` | Ordner mit den Quellen der Komponente |
| `componentBaseDir` | `${project.basedir}/target/components/` | Ordner, in dem die Komponente zusammengestellt wird |
| `studioUserComponentFolder` | – | Ordner für Benutzerkomponenten von Studio; die fertige Komponente wird dorthin kopiert. Am besten über eine Property in `~/.m2/settings.xml` setzen |
| `componentVersion` | `${project.version}` | Version, die in `HEADER/@VERSION` geschrieben wird |
| `componentReleaseDate` | Build-Datum | Release-Datum, das in `HEADER/@RELEASE_DATE` geschrieben wird (`yyyyMMdd`) |
| `addReleaseLabel` | `true` | Eine Beschriftung mit Version und Build-Datum zu den erweiterten Einstellungen hinzufügen |
| `checkMessageProperties` | `true` | Abbruch, wenn Beschriftungen oder `LONG_NAME` in `_messages.properties` fehlen |
| `checkJetFiles` | `true` | Abbruch, wenn `<%` und `%>` in einem Template nicht ausgeglichen sind |
| `noJars` | `false` | Keine Jars und keine `IMPORTS` hinzufügen (für Komponenten, deren Bibliotheken eine Schwesterkomponente mitbringt) |
| `jarExcludePattern` | – | Regulärer Ausdruck; passende Jars werden dieser Komponente nicht hinzugefügt |
| `excludeScopes` | `system,test,provided` | Scopes von Abhängigkeiten, die nicht hinzugefügt werden. Mit `runtime` ergänzt erhält man das Verhalten der Plugin-Versionen vor 4.1 |
| `keepImports` | `false` | Vorhandene `IMPORTS` behalten, statt sie zu ersetzen |
| `useTalendLibrariesMavenLocation` | `true` | `true`: `MVN`-Koordinaten unter der groupId `org.talend.libraries` (alte Studio-Versionen); `false`: die echten Maven-Koordinaten (empfohlen ab Talend 8) |
| `talendLibrariesGroupId` | `org.talend.libraries` | groupId, die bei `useTalendLibrariesMavenLocation=true` verwendet wird |
| `talendLibrariesVersion` | `6.0.0` | Version, die bei `useTalendLibrariesMavenLocation=true` verwendet wird |
| `compDependencies` | – | Zur Laufzeit benötigte Bibliotheken, die in den `IMPORTS` eingetragen, aber nicht mit der Komponente ausgeliefert werden |

## Beispiel-`pom.xml`

Ein Projekt mit einer Bibliothek und zwei Komponenten, wobei die zweite Komponente die Bibliotheken der ersten verwendet:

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

Die Property `custom_component_folder` wird in `~/.m2/settings.xml` definiert (siehe [8.4](08-build-tests-maven.md#84-das-maven-plugin-für-komponenten)).

## Build-Ausgabe

Ein typisches Log einer Execution:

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

Zurück zum [Inhalt](README.md)
