<!-- translated from de/08-build-tests-maven.md, revision 2026-12-24 -->

# 8. Build process, tests and Maven plugins

## 8.1 Why build components with Maven

A component folder can be maintained by hand: copy jars into it, write the `IMPORTS`, set the version in the descriptor. This works for one small component and fails as soon as the component grows:

| Manual work | Typical problem |
|---|---|
| Copying library jars into the folder | Old versions stay behind; transitive dependencies are forgotten |
| Writing `IMPORTS` in `_java.xml` | A jar is in the folder but not in `IMPORTS`: the job works in Studio and fails after export with `NoClassDefFoundError` |
| Setting `VERSION` and `RELEASE_DATE` | The version in Studio does not match the released code |
| Checking messages | A missing label shows up as a raw key in the Studio UI |
| Testing templates | Errors appear only in Studio, one job at a time |

A Maven build solves all of these in one command, every time.

## 8.2 Project layout of a component project

A component project has two halves that are connected only through generated code:

```
talendcomp_tSQLScriptParser/
├── pom.xml
├── src/main/java/                     1. Java library (runtime logic)
│   └── de/jlo/talendcomp/dbtools/parser/SQLParser.java
├── src/test/java/                     tests for the library and the templates
├── src/main/components/               2. component definition (sources)
│   └── tSQLScriptParser/
│       ├── tSQLScriptParser_java.xml
│       ├── tSQLScriptParser_begin.javajet
│       ├── tSQLScriptParser_end.javajet
│       ├── tSQLScriptParser_messages.properties
│       └── tSQLScriptParser_icon32.png
└── target/components/                 finished component (written by the build)
```

1. The **library** in `src/main/java` is a normal Maven jar. The generated job code calls its classes by fully qualified name.
2. The **component definition** in `src/main/components/<Name>/` holds the descriptor, the templates, messages and icon, but **no jars** and no generated `IMPORTS`: these are added by the build.

One project can contain several components that share one library, for example the JSON components in [talendcomp_tJSONDoc](https://github.com/jlolling/talendcomp_tJSONDoc) (`tJSONDocOpen`, `tJSONDocInput`, `tJSONDocOutput`, `tJSONDocSave` …).

## 8.3 The Maven build lifecycle for a component

```mermaid
flowchart LR
    C["compile<br/>library classes"] --> T["test<br/>library + templates"] --> P["package<br/>project jar"] --> I["install<br/>component assembly<br/>(plugin goal 'component')"]
    I --> TC["target/components/&lt;Name&gt;"]
    I --> SF["Studio user<br/>component folder"]
```

| Phase | Contribution |
|---|---|
| `compile` | Compiles the library |
| `test` | Runs the unit tests of the library and the template tests (8.5, 8.6) |
| `package` | Builds the project jar |
| `install` | The component plugin assembles each component: copies the sources, adds the project jar and its dependencies, writes `IMPORTS`, version and release date, checks messages and templates, copies the result into the Studio user component folder |

Commands:

```bash
mvn clean install                  # full build, including tests and component assembly
mvn clean install -DskipTests      # without tests
mvn test -Dtest=TestTemplates      # one test class
```

Since version 5.0 of the plugin, the component assembly is bound to `install`. `mvn package` builds and tests the jar but does not produce a component.

## 8.4 The component Maven plugin

The plugin `cimt-talendcomp-maven-plugin` ([source](https://github.com/jlolling/talendcomp_maven_plugins), available on Maven Central with groupId `de.cimt.talendcomp`) has one goal, `component`. Each component of the project gets one execution:

```xml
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
            <id>tSQLScriptParser</id>
            <goals>
                <goal>component</goal>
            </goals>
            <configuration>
                <componentName>tSQLScriptParser</componentName>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Only `componentName` is required. Settings that apply to all executions go into the plugin's `configuration`; settings for one component into its execution. The full parameter list is in Appendix [E](appendix-e-maven-plugin-reference.md).

The Studio user component folder differs from machine to machine. Define it as a property in `~/.m2/settings.xml` rather than in the `pom.xml`:

```xml
<settings>
  <profiles>
    <profile>
      <id>talend</id>
      <properties>
        <custom_component_folder>/path/to/talend_user_components</custom_component_folder>
      </properties>
    </profile>
  </profiles>
  <activeProfiles>
    <activeProfile>talend</activeProfile>
  </activeProfiles>
</settings>
```

### What the plugin does, step by step

**1. Copy the sources.** `src/main/components/<Name>` is copied to `target/components/<Name>`. Everything after this works on the copy; the sources are never changed.

**2. Collect the libraries.** The project jar and all its dependencies are copied into the component folder; jars of an earlier build are removed first.

- Dependencies with the scopes in `excludeScopes` (default `system,test,provided`) are left out. `compile` and `runtime` dependencies are included; libraries often need their runtime dependencies in the job.
- Use scope `provided` for libraries that the job runtime already has (for example `log4j-api`), so the component does not bring a second copy.
- Use scope `test` for test libraries such as JUnit and `mock-talend-javajet`.
- `noJars=true` adds no jars and no `IMPORTS` at all. This is useful when several components share one library and one of them carries it.
- `jarExcludePattern` (a regular expression) leaves out single jars for one component.

**3. Write the `IMPORTS`.** For every jar the plugin writes an `IMPORT` element with its Maven coordinates:

```xml
<IMPORT NAME="poi" MODULE="poi-4.1.2.jar" MVN="mvn:org.apache.poi/poi/4.1.2" REQUIRED="true"/>
```

With `useTalendLibrariesMavenLocation=false` the coordinates are the real Maven coordinates of the jar. The default (`true`) puts all jars under the artificial groupId `org.talend.libraries`, which older Studio versions expected. Since Talend 8 the real coordinates work and are the better choice.

**4. Set version and release date.** `VERSION` in the `HEADER` is set to the project version, `RELEASE_DATE` to the build date (or to `componentReleaseDate`). With `addReleaseLabel=true` (default) the plugin also adds a label to the advanced settings that shows version and build date, so users can see which build they have:

```xml
<PARAMETER NAME="RELEASE_LABEL_20170127" FIELD="LABEL" COLOR="0;0;0" NUM_ROW="900">
  <DEFAULT>Release: 1.2 build at: 20170127</DEFAULT>
</PARAMETER>
```

The project version in the `pom.xml` is therefore the **only** place where the version is maintained.

**5. Check the messages.** With `checkMessageProperties=true` (default) the build fails if a parameter, table column or return value has no label in `_messages.properties`, or if `LONG_NAME` is missing.

**6. Check the templates.** With `checkJetFiles=true` (default) the plugin checks that `<%` and `%>` are balanced in every template.

**7. Copy into Studio.** The finished component is copied into `studioUserComponentFolder`. After reloading the components, Studio uses the new build.

> Never edit files in `target/components` or in the Studio user component folder. They are overwritten by the next build. Change the sources in `src/main/components`.

## 8.5 Testing the Java library

The library is ordinary Java and is tested like any other library, with JUnit, without Studio:

```java
// from talendcomp_tSQLScriptParser, src/test/java/.../TestParseSQL.java (shortened)
public class TestParseSQL {

    @Test
    public void testFindWithNames() throws Exception {
        String sql1 = "with ws1 as (\n"
                    + "    select schema_c.function1(x) as alias_x from schema_c.table_c\n"
                    + "), \n"
                    + "ws2 AS(\n"
                    + "    select y from schema_d.table_d\n"
                    + "),ws3 as (select y from schema_d.table_d)\n"
                    + "select ... from schema_a.table_1 ta \n"
                    + "join schema_b.table_b tb using(c) \n"
                    + "join ws1 using(c)";
        SQLParser parser = new SQLParser();
        List<String> tableList = parser.findWithNames(sql1);
        assertEquals(3, tableList.size());
    }

}
```

This is where most of the testing should happen, which is one more reason to keep the logic in the library (see [7.1](07-best-practices.md#71-keep-the-generator-small-move-logic-into-a-library)).

External systems (databases, web services) are replaced in tests by test doubles or local test instances. Keep tests that need a real system in a separate class or Maven profile, so the normal build runs anywhere.

## 8.6 Testing the JET templates without Studio

### The problem

Template errors normally show up only in Studio: after the component was built, Studio reloaded, a job was opened and generated. Every error costs a full round trip. Some errors appear only with a particular combination of settings, and nobody tries all of them by hand.

### mock-talend-javajet

The test library `mock-talend-javajet` ([source](https://github.com/jlolling/mock-talend-javajet), groupId `io.github.jlolling` on Maven Central) translates, compiles and runs the templates in a unit test:

```xml
<dependency>
    <groupId>io.github.jlolling</groupId>
    <artifactId>mock-talend-javajet</artifactId>
    <version>1.1</version>
    <scope>test</scope>
</dependency>
```

It contains:

- **stubs of the code generation API** under their original package names (`INode`, `ElementParameterParser`, `IConnection`, `IMetadataTable`, `CodeGeneratorArgument` …), with the members that component templates use,
- **fake implementations** of nodes, connections, schemas and the job (`FakeNode`, `FakeConnection`, `FakeMetadataTable`, `FakeProcess`); a node created from the descriptor has every parameter at its default value,
- **a JET translator and an in-memory compiler** (`JetTemplate`, `JetComponent`).

Errors are reported with the template file and line, for example `tMyComp_begin.javajet:42: cannot find symbol`. The tests need a JDK (the templates are compiled with `javax.tools`). With scope `test` the library does not end up in the component.

### Level 1: all templates compile with default settings

One test for the whole project finds most errors in the generator code:

```java
public class TestTemplates {

    private static Map<String, JetComponent> components;

    @BeforeClass
    public static void loadComponents() {
        components = JetComponent.loadAll(Paths.get("src/main/components"));
    }

    @Test
    public void testGenerateWithDefaults() {
        List<String> errors = new ArrayList<>();
        for (JetComponent component : components.values()) {
            for (String phase : component.getPhases()) {
                try {
                    component.generate(phase, component.createNode(component.getComponentName() + "_1"));
                } catch (JetTemplateException e) {
                    errors.add(component.getComponentName() + " " + phase + ": " + e.getMessage());
                }
            }
        }
        assertTrue(String.join("\n", errors), errors.isEmpty());
    }

}
```

### Level 2: generate the code for a concrete job setup

A test can build a small job around the component and check the generated code. The values are set as Studio would deliver them (see the table in [2.4](02-jet-code-generator.md#24-the-generators-view-of-the-job)):

```java
JetComponent comp = JetComponent.load(Paths.get("src/main/components/tJSONDocOutput"));

FakeProcess job = new FakeProcess("testjob");
FakeNode input = job.addNode(new FakeNode("tFixedFlowInput_1", "tFixedFlowInput"));
input.setSchema(new FakeMetadataTable("tFixedFlowInput_1")
        .addColumn("id", "id_Integer", false)
        .addColumn("name", "id_String"));

FakeNode node = job.addNode(comp.createNode("tJSONDocOutput_1"));  // all parameters at their defaults
node.setSchema(((FakeMetadataTable) input.getMetadataList().get(0)).copy("tJSONDocOutput_1"));
node.setParam("JSON_DOCUMENT", "tJSONDocOpen_1");                  // COMPONENT_LIST: unique name
node.setParam("PARENT_JSON_PATH", "\"$.items\"");                   // TEXT: Java expression, with quotes
node.setParam("DIE_IF_PARENT_NOT_EXISTS", true);                    // CHECK
FakeConnection.connect(input, node, "row1");

String begin = comp.generate(JetComponent.BEGIN, node);
String main = comp.generate(JetComponent.MAIN, node);
String end = comp.generate(JetComponent.END, node);

assertTrue(main.contains("row1.name"));
```

Settings that are hard to try in Studio (all options of a `CLOSED_LIST`, empty schemas, missing connections) can be tested in a loop.

### Level 3: compile and run the generated code

The generated parts can also be compiled and run. Studio normally provides the frame (one method per subjob, `globalMap`, the `rowXStruct` classes, the loop around `main`); the test has to provide it itself.

The project [talendcomp_tSQLScriptParser](https://github.com/jlolling/talendcomp_tSQLScriptParser) does this in `TestTemplatesGenerated`. It generates the begin and end parts of `tSQLScriptParser` for a node with the settings under test, puts them into a small class together with a stand-in for the iterated subjob, compiles the class with `JavaSourceCompiler` and runs it:

```java
private static ParserJob createJob(Object... params) throws Exception {
    FakeProcess process = new FakeProcess("script_job");
    FakeNode node = process.addNode(component.createNode("tSQLScriptParser_1"));
    for (int i = 0; i < params.length; i += 2) {
        node.setParam((String) params[i], params[i + 1]);
    }
    String className = "ParserJob" + System.nanoTime();
    String cid = "tSQLScriptParser_1";
    StringBuilder src = new StringBuilder();
    src.append("package jobgen;\n");
    src.append("public class ").append(className).append(" implements ").append(ParserJob.class.getCanonicalName()).append(" {\n");
    src.append("public final java.util.Map<String, Object> globalMap = new java.util.HashMap<>();\n");
    src.append("public java.util.Map<String, Object> getGlobalMap() { return globalMap; }\n");
    src.append("public java.util.List<Object[]> run() throws Exception {\n");
    src.append("java.util.List<Object[]> result = new java.util.ArrayList<>();\n");
    src.append(component.generate(JetComponent.BEGIN, node));
    // the iterated subjob
    src.append("result.add(new Object[] {globalMap.get(\"" + cid + "_STATEMENT_INDEX\"), globalMap.get(\"" + cid
            + "_STATEMENT_SQL\"), globalMap.get(\"" + cid + "_STATEMENT_TYPE\"), globalMap.get(\"" + cid + "_STATEMENT_COUNT\")});\n");
    src.append(component.generate(JetComponent.END, node));
    src.append("return result;\n");
    src.append("}\n");
    src.append("}\n");
    Class<?> jobClass = new JavaSourceCompiler().compile("jobgen." + className, src.toString());
    return (ParserJob) jobClass.getDeclaredConstructor().newInstance();
}

@Test
public void testRemoveComments() throws Exception {
    String script = "\"select /*+ parallel(4) */ a from t;\"";
    assertEquals("select /*+ parallel(4) */ a from t", createJob("SQL_SCRIPT", script).run().get(0)[1]);
    assertEquals("select  a from t", createJob("SQL_SCRIPT", script, "REMOVE_COMMENTS", true).run().get(0)[1]);
}
```

The line marked "the iterated subjob" stands for everything Studio would place inside the loop (see [5.3](05-connectors.md#53-iterate)). It records the `globalMap` values of every iteration, so the test can check the return values the way an iterated component would see them.

This level is worth the effort for components whose generated code contains real logic or a loop structure that spans several parts.

### Strict nodes: finding parameters that do not exist

A node created from the descriptor is **strict**: reading a parameter that `_java.xml` does not declare throws an exception. In Studio such a read returns `null` without any message, which hides typos (`"__DIE_ON_EROR__"`) and parameters that were removed from the descriptor but are still read in a template.

### Limits

- The stubs cover what component templates typically use. A template that calls another Talend method does not compile until the method is added to the stub.
- `<%@ include %>` is not supported.
- The test cannot replace a final check in Studio (see 8.7).

## 8.7 Testing in Studio

Automated tests check the templates; a test in Studio checks the integration:

- Keep a set of **test jobs** for each component: one per important feature and connector combination (in a flow, iterated, with OnComponentOk, with a reject output, inside a parallel iteration).
- After each build, reload the components and **look at the generated code** of the test jobs (*Code* tab), in particular after changes to begin/end structure.
- **Run** the test jobs, and at least once **build and run the exported job** outside Studio. This finds missing `IMPORTS`.
- Test with **both** Talend Studio and Talaxie if you support both.

## 8.8 Versioning, release and distribution

- **One version**, maintained in the `pom.xml`. The plugin writes it into the descriptor.
- Increase the version for every release that users receive. Studio shows it in the advanced settings (release label) and in the component's tool tip, which makes support questions easy to answer.
- **Distribute** the finished component folder `target/components/<Name>` as a zip file, for example as a GitHub release. Users unpack it into their user component folder.
- Libraries that other projects may use can be published to Maven Central; components themselves are not Maven artifacts.

## 8.9 Checklist before a release

- [ ] `mvn clean install` runs without errors, including:
  - [ ] unit tests of the library
  - [ ] template tests (at least level 1)
  - [ ] message check and JET check of the plugin
- [ ] Version increased in `pom.xml`
- [ ] Test jobs generated and run in Studio
- [ ] One test job exported, built and run outside Studio
- [ ] Documentation updated (parameters, return values, changes)
- [ ] Release created from `target/components/<Name>`

---

Previous: [7. Best practices](07-best-practices.md) · Next: [Appendix A: Descriptor XML reference](appendix-a-descriptor-reference.md)
