# Developing JET-based Talend Components – Outline

## Part I – Foundations

### 1. Introduction
- 1.1 Purpose and audience (Java developers who know Talend jobs as users)
- 1.2 What a custom component is, and when to write one instead of using a routine or tJava
- 1.3 Examples used in this guide (components tReplaceNull, tSQLScriptParser, tJSONDocInputStream; four example jobs as import archive)
- 1.4 Conventions and prerequisites (Studio version, Java version, folder layout)

### 2. JET: a template-based Java code generator
- 2.1 The idea: code that writes code (generation time vs. job runtime)
- 2.2 JET syntax
  - Directives `<%@ jet ... %>` (package, class, imports, skeleton)
  - Scriptlets `<% %>`, expressions `<%= %>`, template text
- 2.3 Two levels of Java in one file: generator code vs. generated code
  - Telling them apart when reading
  - Common mistakes: quoting, escaping, variables in the wrong scope
- 2.4 The `CodeGeneratorArgument` and access to the node (`INode`, `ElementParameterParser`, metadata, connections)
- 2.5 Debugging templates: reading the generated code, typical JET compile errors

## Part II – Component Anatomy

### 3. Structure of a component
- 3.1 Folder layout and naming conventions
- 3.2 The descriptor `<name>_java.xml`
  - HEADER, FAMILIES, DOCUMENTATION
  - CONNECTORS (short preview, full detail in Chapter 5)
  - PARAMETERS / ADVANCED_PARAMETERS (field types, SHOW_IF, defaults)
  - CODEGENERATION / IMPORTS (libraries)
  - RETURNS (global variables like `NB_LINE`)
- 3.3 `_messages.properties`, icons, and the Studio's component cache

### 4. The code parts: begin, main, end, finally
- 4.1 Why the code is split into parts
- 4.2 `_begin.javajet`: initialisation, opening resources, and the start of the loop for input components
- 4.3 `_main.javajet`: per-row processing, input and output rows
- 4.4 `_end.javajet`: closing the loop, writing statistics, setting globalMap returns
- 4.5 `_finally.javajet`: releasing resources reliably when errors occur
- 4.6 The "sandwich" principle: how the begin/main/end parts of several components in one flow nest inside each other (diagram)
- 4.7 Component roles and the parts each one needs
  - Start/input components (loop opened in begin, closed in end)
  - Intermediate components (main only)
  - Output components
  - Standalone components (no flow)
- 4.8 Variable scoping and naming with `cid` (unique names per component instance)
- 4.9 Error handling: `die on error`, exceptions, and passing errors to the job

## Part III – Connectors and Job Integration

### 5. Connectors and where they act in the job
- 5.1 Overview: data connectors vs. trigger connectors
- 5.2 Row connectors
  - FLOW (main), LOOKUP, REJECT, FILTER
  - Declaring MIN/MAX input and output
  - Schemas and access to columns in templates
- 5.3 ITERATE: the loop is generated around the downstream subjob
- 5.4 Subjob triggers: OnSubjobOk / OnSubjobError
  - Where the code is placed (after the subjob's end parts or its try/catch)
- 5.5 Component triggers: OnComponentOk / OnComponentError
  - Where the code is placed (after the component's end part)
  - How that differs from the subjob level
- 5.6 RunIf: condition evaluation
- 5.7 Summary table: connector × code position × typical use
- 5.8 Diagram: one sample job with its generated code skeleton side by side

### 6. From JET template to job code
- 6.1 Overview of the pipeline: `javajet` → JET compiler/translator → generator classes → code generator → job class
- 6.2 Step 1: compiling the templates into generator (emitter) classes, and caching (`.JETEmitters`, when the cache is rebuilt)
- 6.3 Step 2: the code generator walks the job graph
  - Subjobs and subtrees
  - Order in which begin/main/end/finally are called for each node
- 6.4 Framework templates: header, footer, subprocess header/footer, and how they wrap component code
- 6.5 Structure of the generated job class (main, `runJobInTOS`, one method per subjob, globalMap, try/catch/finally)
- 6.6 Walkthrough: the running example traced from template to final Java
- 6.7 Compilation and packaging of the job (classpath from IMPORTS, export, build)

## Part IV – Practice

### 7. Best practices and patterns
- Keep generator logic small and move runtime logic into a library JAR
- Readable generated code, logging, performance with many rows
- Compatibility across Studio versions

### 8. Build process, tests and Maven plugins
- 8.1 Why build components with Maven instead of maintaining the component folder by hand
  - Problems with manual work: outdated jars, missing or wrong IMPORTS, version not in sync, JET errors found only in Studio
- 8.2 Project layout of a component project
  - Two halves: Java library (`src/main/java`) and component definition (`src/main/components/<Name>/`)
  - Several components in one project
  - Moving runtime logic into the library to keep templates small (link to Chapter 7)
- 8.3 The Maven build lifecycle for a component
  - `compile` → `test` → `package` (project jar) → `install` (component assembly)
  - What each phase contributes; why `mvn package` alone doesn't produce a component (plugin 5.0)
  - Diagram: from sources to the finished component in the Studio user component folder
- 8.4 The component Maven plugin (`cimt-talendcomp-maven-plugin`)
  - Configuration: one `<execution>` per component, `componentName`, `studioUserComponentFolder` (better as a property in `~/.m2/settings.xml`)
  - Copying `src/main/components` to `target/components`
  - Adding the project jar and its dependencies to the component, removing obsolete jars
    - Scopes: `excludeScopes`, `provided` for libraries the job runtime already has, `runtime` dependencies
    - `noJars` and `jarExcludePattern` for components that share libraries
  - Generating the `IMPORTS` in `_java.xml` (Talend libraries location vs. the plain Maven location)
  - Version and release date: taken from the project version and written into the descriptor; never edited by hand
  - Checks: required message keys, `LONG_NAME`, balanced JET marks `<% %>`
  - Copying the finished component to the Studio user component folder
  - What not to edit by hand in `target/components`
- 8.5 Testing the Java library
  - Plain unit tests (JUnit) for the runtime classes, independent of Studio
  - Test data, mocking external systems
- 8.6 Testing the JET templates without Studio (`mock-talend-javajet`)
  - The problem: template errors normally appear only in Studio or in the generated job
  - How it works: stubs of the code generation API, fake nodes, connections and schemas, defaults read from `_java.xml`, in-memory JET translator and compiler
  - Level 1: all templates of all components translate, compile and generate with default settings
  - Level 2: generate code for a specific job setup (input component, schema, connection, parameters) and check it with assertions
  - Level 3: compile and run the generated code in a frame class (globalMap, row structs, loop around `main`)
  - Finding parameters the templates read but `_java.xml` doesn't declare
  - Error messages with template file and line number
- 8.7 Testing in Studio
  - Test jobs per component and feature, reloading components, checking the generated code tab
  - What still needs a real job run (Studio integration, connectors, other components in the flow)
- 8.8 Versioning, release and distribution
  - Version in `pom.xml` as the single source
  - Running the build: `mvn clean install`, `-DskipTests`, single tests
  - Publishing (GitHub releases, Maven Central for libraries), compatibility with Talend Studio and Talaxie
- 8.9 Checklist: what a build has to pass before a component is released

## Appendices
- A. Reference of the descriptor XML elements
- B. Common `ElementParameterParser` / `INode` API calls
- C. Troubleshooting (JET compile errors, "component not shown", code that does not compile)
- D. Glossary (subjob, cid, node, emitter, ...)
- E. Reference of the Maven plugin parameters and a sample `pom.xml`
