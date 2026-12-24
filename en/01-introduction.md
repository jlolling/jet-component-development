<!-- translated from de/01-introduction.md, revision 2026-12-24 -->

# 1. Introduction

## 1.1 Purpose and audience

This guide explains how custom components for Talend Studio (Talend Open Studio, Talend 8) and Talaxie are built. It is written for Java developers who already use Talend jobs and now want to write their own components.

After reading it you should be able to:

- read and write JET templates,
- explain which code a component contributes to a job and where that code ends up,
- choose the right connectors for a component,
- follow a component from its template files to the Java class of a job,
- build, test and deliver components with Maven.

## 1.2 What a custom component is

A Talend job is a Java program. Studio does not interpret the job at runtime: it **generates Java source code** from the job design, compiles it and runs it. Every component in the job contributes pieces of that Java code.

A custom component is therefore not a plugin that runs inside Studio. It is a set of **code templates** plus a **descriptor** that tells Studio which settings the component has and how it may be connected. When a job is generated, Studio runs the templates and pastes their output into the job class.

```mermaid
flowchart LR
    A[Job design in Studio] --> B[Code generator]
    C[Component templates<br/>begin / main / end / finally] --> B
    B --> D[Job class .java]
    D --> E[Compiler]
    E --> F[Runnable job]
```

### When a component is the right choice

| Situation | Better choice |
|---|---|
| A few lines of Java used once in one job | `tJava`, `tJavaRow`, `tJavaFlex` |
| A helper function used in expressions in many jobs | A routine |
| Logic that needs settings in the UI, a schema, connectors, libraries, and is used in many jobs or by other people | **A custom component** |
| Access to a system or file format that Talend does not support | **A custom component** |

A component gives users a clear UI, hides the technical details, brings its libraries with it, and is tested once instead of in every job.

## 1.3 Examples used in this guide

The guide uses real components and real jobs instead of invented ones. The sources of the components are public, and the jobs can be downloaded and imported into Studio (see [Importing the example jobs](#importing-the-example-jobs)). The generated code shown in the guide was produced by Studio's code generator for these jobs; in your Studio the code will be the same apart from details such as line numbers.

**Components**

- **`tReplaceNull`** is the main running example. It sits in a data flow and replaces `null` values with defaults. It has a begin, a main and an end part, a schema, a table parameter and a return value, and is small enough to read completely.
- **`tSQLScriptParser`** splits an SQL script into statements and iterates over them. It shows a component that opens a loop in its begin part and closes it in its end part, with an `ITERATE` connector.
- **`tJSONDocInputStream`** shows a component that releases a file in its finally part.

**Jobs**

| Job | Components and connections | Used for |
|---|---|---|
| `test_tReplaceNull` | `tFixedFlowInput_1` → `row1` → `tSchemaComplianceCheck_1` → `row3` → `tReplaceNull_1` → `row2` → `tLogRow_1` | Code parts, nesting of a flow (Chapters 4, 6) |
| `sqlscript_parser_scenario` | `tSQLScriptParser_1` → Iterate → `tJava_1` → two RunIf links → `tPostgresqlRow_1` / `tPostgresqlInput_1` → `row1` → `tLogRow_1` | Iterate and RunIf (Chapter 5) |
| `test_tPostgresqlTableTransfer_parallel` | `tLoop_1` → Iterate → `tPostgresqlConnection_2` → OnComponentOk → `tPostgresqlConnection_3` → OnSubjobOk → `tPostgresqlTableTransfer_1` | OnComponentOk (Chapter 5) |
| `test_tJSONDocOutput_null_empty` | `tJSONDocOpen_1` → OnSubjobOk → `tFixedFlowInput_1` → `row1` → `tJSONDocOutput_1`; `tFixedFlowInput_1` → OnSubjobOk → `tJSONDocSave_1` | OnSubjobOk, structure of the job class (Chapters 5, 6) |

### Importing the example jobs

The four jobs are available as an archive: [examples/jet-doc-example-jobs.zip](../examples/jet-doc-example-jobs.zip).

1. Install the components the jobs use into your user component folder: `tReplaceNull`, `tSQLScriptParser`, the tJSONDoc components and `tPostgresqlTableTransfer` (from [talendcomp_tDBTableTransfer](https://github.com/jlolling/talendcomp_tDBTableTransfer)). Reload the components.
2. In Studio, right-click *Job Designs* in the repository and choose *Import items*.
3. Select *Select archive file*, choose `jet-doc-example-jobs.zip`, select all items and click *Finish*.

The jobs appear in the folder `jet_doc_examples`. Passwords and connection data were removed from the database jobs; they only need to be **generated**, not run, because Chapter 5 looks at their code. To see the generated code, open a job and switch to the *Code* tab.

![Job test_tReplaceNull](../images/job_test_tReplaceNull.png)

*Job `test_tReplaceNull`*

![Job sqlscript_parser_scenario](../images/job_sqlscript_parser_scenario.png)

*Job `sqlscript_parser_scenario`*

![Job test_tPostgresqlTableTransfer_parallel](../images/job_test_tPostgresqlTableTransfer_parallel.png)

*Job `test_tPostgresqlTableTransfer_parallel` (the connection components are labelled "source" and "target")*

![Job test_tJSONDocOutput_null_empty](../images/job_test_tJSONDocOutput_null_empty.png)

*Job `test_tJSONDocOutput_null_empty`*

### Key settings of the example jobs

If you cannot import the archive, or want to build the jobs yourself, these are the settings that matter for the examples; everything else stays at its default.

**`test_tReplaceNull`**

- `tFixedFlowInput_1`: schema with the columns `boolean_value` (Boolean), `string_value` (String), `date_value` (Date, pattern `"dd-MM-yyyy"`), `integer_value` (Integer), `double_value` (Double), `float_value` (Float), `short_value` (Short), `long_value` (Long), `bigdecimal_value` (BigDecimal), `int_value` (Integer, **not nullable**), `key_col` (String, **key**), `doc_value` (Document), `object_value` (Object). *Use Inline Table* with four rows that leave most values empty (`null`).
- `tSchemaComplianceCheck_1`: *Check all columns from schema*.
- `tReplaceNull_1`: *Ignore null value in key columns* checked; in the table *Columns*, replacement `"--"` for `string_value`.
- `tLogRow_1`: mode *Table*.

**`sqlscript_parser_scenario`**

- `tSQLScriptParser_1`: SQL script `"update mytable set somefield=1; call my_procedure();"`.
- `tJava_1`: no code.
- RunIf to `tPostgresqlRow_1`: `"query".equals(((String)globalMap.get("tSQLScriptParser_1_STATEMENT_TYPE"))) == false`.
- RunIf to `tPostgresqlInput_1`: `"query".equals(((String)globalMap.get("tSQLScriptParser_1_STATEMENT_TYPE")))`, query `((String)globalMap.get("tSQLScriptParser_1_STATEMENT_SQL"))`, followed by a `tLogRow_1`.

**`test_tPostgresqlTableTransfer_parallel`**

- `tLoop_1`: *For* loop from 1 to 10.
- Iterate connection to `tPostgresqlConnection_2`: *Enable parallel execution* with 8 threads.
- `tPostgresqlConnection_2` and `tPostgresqlConnection_3`: any PostgreSQL connection settings.
- `tPostgresqlTableTransfer_1` (component of the project [talendcomp_tDBTableTransfer](https://github.com/jlolling/talendcomp_tDBTableTransfer)): any source and target table.

**`test_tJSONDocOutput_null_empty`**

- `tJSONDocOpen_1`: *Empty object*.
- `tFixedFlowInput_1`: schema `null_value` (String), `empty_value` (String); *Use Single Table* with the values `null` and `""`.
- `tJSONDocOutput_1`: JSON document of `tJSONDocOpen_1`, parent path `"$"`, output structure *Single object*.
- `tJSONDocSave_1`: output to the console, pretty print.

## 1.4 Conventions and prerequisites

### Prerequisites

- Talend Studio 8 or Talaxie, running on **Java 17**.
- A JDK 17 or newer and Maven 3 for the build (Chapter 8).
- Basic knowledge of Talend jobs: subjobs, row connections, triggers, schemas, `globalMap`.

### Conventions

- `tMyComponent` stands for the name of any component.
- `cid` is the unique name of a component instance in a job, for example `tReplaceNull_1` (see [4.8](04-code-parts.md#48-variable-names-and-the-cid)).
- **Generation time** means the moment Studio generates the job's Java code. **Runtime** means the moment the job runs.
- Code examples are shortened where only a part matters; `...` marks left-out code.

### Where Studio looks for custom components

Studio loads custom components from the **user component folder**, which is set in the Studio preferences (*Talend → Components → User component folder*). Each component is a subfolder there whose name is the component name.

---

Next: [2. JET: a template-based Java code generator](02-jet-code-generator.md)
