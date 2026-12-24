<!-- translated from de/appendix-d-glossary.md, revision 2026-12-24 -->

# Appendix D: Glossary

| Term | Meaning |
|---|---|
| **begin, main, end, finally** | The code parts of a component: before the first row, per row, after the last row, and in the `finally` block of the subjob ([Chapter 4](04-code-parts.md)) |
| **cid** | Unique name of a component instance in a job, e.g. `tReplaceNull_1`; `node.getUniqueName()`. Used as prefix or suffix for all generated names |
| **code generator** | The part of Studio that turns a job design into Java source code (`CodeGenerator`) |
| **component** | A folder with descriptor, templates, messages, icon and libraries that Studio offers in the palette |
| **connector** | A type of connection a component accepts or offers, declared in `CONNECTORS` ([Chapter 5](05-connectors.md)) |
| **context** | The set of context variables of a job, available as `context.<name>` at runtime |
| **descriptor** | The file `<name>_java.xml` |
| **ECodePart** | Enum of the code parts: `BEGIN`, `MAIN`, `END`, `FINALLY`, plus internal ones such as `PROCESS_DATA_BEGIN` |
| **EConnectionType** | Enum of the connection types in the API: `FLOW_MAIN`, `ITERATE`, `ON_SUBJOB_OK` … |
| **emitter** | Older name for a translator class (from EMF: "Java Emitter Templates") |
| **family** | Palette folder of a component; also decides the package of its translators |
| **framework templates** | Studio's own JET templates (`header.javajet`, `subprocess_header.javajet` …) that generate the code around the components ([6.4](06-template-to-job-code.md#64-framework-templates)) |
| **generation time** | The moment Studio generates the job's source code; the code inside `<% %>` runs then |
| **globalMap** | `Map<String, Object>` shared by the whole job at runtime; carries return values and shared objects |
| **IMPORTS** | The list of libraries in the descriptor that the generated code needs |
| **JET** | Java Emitter Templates, the template engine from the Eclipse Modeling Framework |
| **`.javajet`** | File extension of Talend's JET templates |
| **`.JETEmitters`** | Hidden project in the Studio workspace that caches the translator classes |
| **node** | A component instance in a job, as seen by the templates (`INode`) |
| **resourceMap** | A map local to one subjob method, for objects that the finally part needs |
| **return value** | A value a component publishes in `globalMap` as `<cid>_<NAME>`, declared in `RETURNS` |
| **row struct** | The generated class `<connection>Struct` that holds one row of a connection |
| **runtime** | The moment the job runs |
| **schema** | The column definition of a component or connection (`IMetadataTable`) |
| **subjob** | A group of components connected by row and iterate connections; one Java method in the job class |
| **subtree** | The code generator's model of a subjob (`NodesSubTree`) |
| **translator** | The Java class generated from a template, with a `generate()` method; package `org.talend.designer.codegen.translators.<family>` |
| **trigger** | A connection without data that decides when another subjob runs: OnSubjobOk, OnComponentOk, RunIf … |
| **user component folder** | The folder from which Studio loads custom components |

---

Back to [contents](README.md)
