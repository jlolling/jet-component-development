<!-- translated from de/06-template-to-job-code.md, revision 2026-12-24 -->

# 6. From JET template to job code

## 6.1 Overview of the pipeline

Between a `.javajet` file and a running job there are two separate steps, which happen at different times:

1. **Template translation** (when Studio loads the components): every template becomes a Java class, the *translator*, which is compiled and cached.
2. **Job code generation** (every time a job is saved, run or built): the code generator walks through the job and calls the translators of all components, together with Studio's own framework templates, and joins the output into one Java class.

```mermaid
flowchart TB
    subgraph T["Step 1: when components are loaded"]
        direction LR
        J1["tReplaceNull_begin.javajet<br/>tReplaceNull_main.javajet<br/>tReplaceNull_end.javajet"] -->|"JET translation<br/>(TalendJETCompiler)"| J2["TReplaceNullBeginJava.java<br/>TReplaceNullMainJava.java<br/>TReplaceNullEndJava.java"]
        J2 -->|javac| J3["translator classes<br/>(cached in .JETEmitters)"]
    end
    subgraph G["Step 2: for every job"]
        direction LR
        P["Job design<br/>(nodes, connections)"] --> CG["Code generator<br/>(CodeGenerator)"]
        FW["Framework templates<br/>header, subprocess_header,<br/>component_part_header … footer"] --> CG
        J3 --> CG
        CG --> JC["test_tReplaceNull.java"]
    end
    JC -->|javac + libraries from IMPORTS| R["Runnable job"]
```

## 6.2 Step 1: templates become translator classes

Studio translates each template with a JET compiler (class `TalendJETCompiler` in the plugin `org.talend.designer.codegen`). The result is an ordinary Java class with one method, `generate(Object argument)`, that returns the generated code as a `String`.

### Package and class name

Component templates do not name a package or class. Studio derives them:

- **Package:** `org.talend.designer.codegen.translators.<family>`, where `<family>` is the first palette family of the component in lower case, with special characters replaced by `_` (`Processing` → `processing`, `Custom Code` → `custom_code`, `Logs & Errors` → `logs_errors`).
- **Class:** the component name with a capital first letter, the part name, and `Java`: `tReplaceNull` + `end` → `TReplaceNullEndJava`.

This is where the word *translators* comes from.

### What a translator looks like

The template `tReplaceNull_end.javajet`

```jsp
<%@ jet
imports="
    org.talend.core.model.process.INode
    org.talend.designer.codegen.config.CodeGeneratorArgument
"
%>
<%
CodeGeneratorArgument codeGenArgument = (CodeGeneratorArgument) argument;
INode node = (INode)codeGenArgument.getArgument();
String cid = node.getUniqueName();
%>

globalMap.put("<%=cid %>_NB_LINE",nb_line_<%=cid%>);
```

is translated into:

```java
package org.talend.designer.codegen.translators.processing;

import org.talend.core.model.process.INode;
import org.talend.designer.codegen.config.CodeGeneratorArgument;

public class TReplaceNullEndJava
{
  protected static String nl;
  public static synchronized TReplaceNullEndJava create(String lineSeparator)
  {
    nl = lineSeparator;
    TReplaceNullEndJava result = new TReplaceNullEndJava();
    nl = null;
    return result;
  }

  public final String NL = nl == null ? (System.getProperties().getProperty("line.separator")) : nl;
  protected final String TEXT_1 = "";
  protected final String TEXT_2 = NL + NL + "globalMap.put(\"";
  protected final String TEXT_3 = "_NB_LINE\",nb_line_";
  protected final String TEXT_4 = ");";

  public String generate(Object argument)
  {
    final StringBuffer stringBuffer = new StringBuffer();
    stringBuffer.append(TEXT_1);

CodeGeneratorArgument codeGenArgument = (CodeGeneratorArgument) argument;
INode node = (INode)codeGenArgument.getArgument();
String cid = node.getUniqueName();

    stringBuffer.append(TEXT_2);
    stringBuffer.append(cid );
    stringBuffer.append(TEXT_3);
    stringBuffer.append(cid);
    stringBuffer.append(TEXT_4);
    return stringBuffer.toString();
  }
}
```

The translation is mechanical:

| Template | Translator |
|---|---|
| `imports="..."` | `import` statements |
| Template text | Constants `TEXT_1`, `TEXT_2` …, appended with `stringBuffer.append(TEXT_n)` |
| `<% code %>` | The code, copied into `generate()` as it is |
| `<%= expr %>` | `stringBuffer.append(expr)` |
| `argument` | The parameter of `generate()` |

Reading a translator explains many JET errors at once. A `<% } %>` that closes a block opened in another scriptlet is simply a `}` in `generate()`; a missing one makes `generate()` fail to compile. A local variable declared in a scriptlet is a local variable of `generate()` and is visible in all later scriptlets of the same template, but not in other templates of the same component: begin, main and end are separate classes.

### Where the translators are cached

Studio keeps the translators in a hidden project in the workspace:

```
<workspace>/.JETEmitters/
├── src/org/talend/designer/codegen/translators/processing/TReplaceNullEndJava.java
├── runtime/org/talend/designer/codegen/translators/processing/TReplaceNullEndJava.class
└── JetPersistenceJAVA          (index of the translated templates)
```

When Studio starts or the components are reloaded, it checks which templates changed and translates only those. If a translation is stale, close Studio and delete `.JETEmitters`; Studio translates all templates again at the next start (which takes a while).

The `.java` files in `src/` are useful when a template does not compile: Studio's error log names a line in the translator, and the translator source shows which template code it belongs to.

## 6.3 Step 2: the code generator walks the job

When a job is generated, Studio's `CodeGenerator` works on a prepared model of the job:

1. **Split into subjobs.** The job is split into *subtrees* (class `NodesSubTree`): each subtree is one subjob, starting at a component without incoming row or iterate connection. Row and iterate connections stay inside a subtree; triggers (OnSubjobOk, OnComponentOk, RunIf, error triggers) connect subtrees.
2. **Generate the class header** (template `header.javajet`): package, imports, class declaration, the row structs, the error handler methods.
3. **For each subtree, generate one method** (templates `subprocess_header.javajet` … `subprocess_footer.javajet`). Inside the method, the code of all components is generated in the nesting order shown in [4.6](04-code-parts.md#46-the-nesting-of-a-flow).
4. **Generate the class footer** (template `footer.javajet`): `main()`, `runJob()`, `runJobInTOS()` with the calls of the first subjobs, context handling.

For each component part the code generator does three things:

```mermaid
flowchart LR
    H["component_part_header.javajet<br/>marker comment, currentComponent,<br/>statistics, start time"] --> C["translator of the component<br/>e.g. TReplaceNullBeginJava.generate()"] --> F["component_part_footer.javajet<br/>marker comment, end time,<br/>OnComponentOk / RunIf calls"]
```

It builds a `CodeGeneratorArgument` with the node, the part (`ECodePart.BEGIN`, `MAIN`, `END`, `FINALLY` …) and some flags (statistics, tracing, multi-threading), and passes it to the translators. This is the `argument` the templates receive.

Between the parts of different components the generator inserts:

- `subtree_begin.javajet` / `subtree_end.javajet`: the `if (rowX != null) {` … `}` around branches behind components with conditional outputs,
- `close_blocks_code.javajet`: closing braces for blocks that the framework opened,
- `iterate_subprocess_header.javajet` / `iterate_subprocess_footer.javajet`: the thread handling for parallel iterations.

### Generation order inside one subjob

For the subjob of `test_tReplaceNull` the generator produces (line numbers of the generated file):

| Line | Part |
|---|---|
| 3899 | `tLogRow_1 begin` |
| 4139 | `tReplaceNull_1 begin` |
| 4205 | `tSchemaComplianceCheck_1 begin` |
| 4406 | `tFixedFlowInput_1 begin` (opens the loop) |
| 4499 | `tFixedFlowInput_1 main` |
| 4541 | `tSchemaComplianceCheck_1 main` |
| 4606 | `tReplaceNull_1 main` (inside `if (row3 != null)`) |
| 4650 | `tLogRow_1 main` |
| 4888 | `tFixedFlowInput_1 end` (closes the loop) |
| 4918 | `tSchemaComplianceCheck_1 end` |
| 4943 | `tReplaceNull_1 end` |
| 4970 | `tLogRow_1 end` |
| 5045 – 5108 | finally parts, in the same order as the end parts |

Between the main and end parts there are also the parts `process_data_begin` and `process_data_end` for every component. Studio generates them itself; they contain only the marker comment and `currentComponent` for most components.

## 6.4 Framework templates

The framework templates are part of Studio, in the folder `jet_stub` of the plugin `org.talend.designer.codegen`. They are JET templates like those of a component and are translated the same way.

| Template | Generates |
|---|---|
| `header.javajet` | Package, imports, class declaration, fields (`globalMap`, `ok_Hash`, `start_Hash` …), the class `TalendException`, the methods `<cid>_error()` and `<cid>_onSubJobError()` |
| `subprocess_header.javajet` | Start of a subjob method: `public void <start>Process(final java.util.Map<String, Object> globalMap)`, `resourceMap`, `try {` |
| `component_part_header.javajet` | Before each part: marker comment `[cid part ] start`, `currentComponent = "<cid>";`, `ok_Hash`/`start_Hash` in begin, statistics |
| `component_part_footer.javajet` | After each part: marker comment `stop`, `ok_Hash`/`end_Hash` in end, the calls of OnComponentOk and RunIf targets after the end part |
| `subtree_begin.javajet`, `subtree_end.javajet` | Branches for conditional outputs |
| `close_blocks_code.javajet` | Closing braces of framework blocks |
| `subprocess_footer.javajet` | End of a subjob method: OnSubjobOk calls, `catch`, `finally` with the finally parts of all components |
| `iterate_subprocess_header.javajet`, `iterate_subprocess_footer.javajet` | Threads for parallel iteration |
| `footer.javajet` | `main()`, `runJob()`, `runJobInTOS()`, context loading, calls of tPrejob, the first subjobs and tPostjob |
| `default_template.javajet` | The text "The … part of … compile with error …" used when a component translator fails |

You do not change these templates. Knowing them explains code in the job that does not come from any component.

## 6.5 Structure of the generated job class

A generated job class, for example `test_tJSONDocOutput_null_empty.java`, is organised like this:

```java
package <project>.test_tjsondocoutput_null_empty_0_1;     // project name in lower case, job name, version

import routines.*;
...

public class test_tJSONDocOutput_null_empty implements TalendJob {
    // fields: context, globalMap, ok_Hash, start_Hash, end_Hash, status, errorCode …

    private class TalendException extends Exception { ... }      // knows currentComponent

    // error handlers, one per component (header.javajet)
    public void tJSONDocOpen_1_error(Exception exception, String errorComponent, Map<String, Object> globalMap) ...
    public void tFixedFlowInput_1_error(...) ...
    public void tJSONDocOutput_1_error(...) ...
    public void tJSONDocSave_1_error(...) ...

    // subjob error handlers, one per subjob
    public void tJSONDocOpen_1_onSubJobError(...) ...
    public void tFixedFlowInput_1_onSubJobError(...) ...
    public void tJSONDocSave_1_onSubJobError(...) ...

    // one method per subjob
    public void tJSONDocOpen_1Process(final Map<String, Object> globalMap) throws TalendException {
        ... begin / main / end of tJSONDocOpen_1 ...
        tFixedFlowInput_1Process(globalMap);                 // OnSubjobOk
        ... finally of tJSONDocOpen_1 ...
    }

    public static class row1Struct implements ... { ... }   // row struct of connection row1

    public void tFixedFlowInput_1Process(final Map<String, Object> globalMap) throws TalendException {
        ... tJSONDocOutput_1 begin, tFixedFlowInput_1 begin (loop) ...
        ... main parts ...
        ... end parts ...
        tJSONDocSave_1Process(globalMap);                    // OnSubjobOk
        ... finally parts ...
    }

    public void tJSONDocSave_1Process(final Map<String, Object> globalMap) throws TalendException { ... }

    // footer.javajet
    public static void main(String[] args) { ... runJobInTOS(args) ... }
    public String[][] runJob(String[] args) { ... }          // used by tRunJob
    public int runJobInTOS(String[] args) {
        ... parse arguments, load context ...
        try {
            tJSONDocOpen_1Process(globalMap);                // first subjob
        } catch (TalendException e_tJSONDocOpen_1) {
            globalMap.put("tJSONDocOpen_1_SUBPROCESS_STATE", -1);
            e_tJSONDocOpen_1.printStackTrace();               // runs the error handlers
        }
        ... end statistics, return exit code ...
    }
}
```

Key points:

- **One method per subjob**, named `<first component>Process`. All components of a subjob share this method, which is why the `cid` suffix on variables is necessary.
- **The state of a subjob** is kept in `globalMap` as `<start>_SUBPROCESS_STATE`: `0` while running, `1` when finished, `-1` after an error.
- **`runJobInTOS`** calls only the subjobs that are not the target of any trigger (plus the special subjobs of tPrejob and tPostjob, which come first and last). All other subjobs are reached through the trigger calls inside the methods.
- **Error handling** goes through `TalendException.printStackTrace()`. It looks up the method `<currentComponent>_error` by reflection and calls it; that method runs the OnComponentError target or, if there is none, the subjob's `_onSubJobError` method.

## 6.6 Walkthrough: tReplaceNull from template to job

Putting it together for `tReplaceNull_1` in `test_tReplaceNull`:

**1. Template** `tReplaceNull_end.javajet` (see [6.2](#what-a-translator-looks-like)).

**2. Translator** `TReplaceNullEndJava`, compiled once when Studio loads the component.

**3. Code generation.** The code generator reaches `tReplaceNull_1` in the end phase of the subjob `tFixedFlowInput_1`. It calls

- `ComponentPartHeader.generate(...)` with the node and `ECodePart.END`,
- `TReplaceNullEndJava.generate(...)` with the same argument,
- `ComponentPartFooter.generate(...)`.

**4. Result** in `test_tReplaceNull.java`:

```java
/**
 * [tReplaceNull_1 end ] start                              ← component_part_header
 */
currentComponent="tReplaceNull_1";                          ← component_part_header

globalMap.put("tReplaceNull_1_NB_LINE",nb_line_tReplaceNull_1);   ← TReplaceNullEndJava

ok_Hash.put("tReplaceNull_1", true);                        ← component_part_footer
end_Hash.put("tReplaceNull_1", System.currentTimeMillis()); ← component_part_footer

/**
 * [tReplaceNull_1 end ] stop                               ← component_part_footer
 */
```

The begin part gets the same frame, plus initialisation from the framework before the component's own code:

```java
/**
 * [tReplaceNull_1 begin ] start
 */
ok_Hash.put("tReplaceNull_1", false);
start_Hash.put("tReplaceNull_1", System.currentTimeMillis());
currentComponent="tReplaceNull_1";
int tos_count_tReplaceNull_1 = 0;

// helper to transfer values with null check                ← TReplaceNullBeginJava
final class Helper_tReplaceNull_1 {
...
```

`ok_Hash` and `end_Hash` are what Studio uses for statistics and for the job's run report. Note that the framework also declares variables with the `cid` (`tos_count_tReplaceNull_1`); avoid these names in your own code.

## 6.7 Compilation and packaging of the job

### In Studio

Studio writes the generated class into a Maven project inside the workspace (Talend 7 and later):

```
<workspace>/<PROJECT>/poms/jobs/process/<folder>/<job>_<version>/
└── src/main/java/<project>/<job>_<version>/<Job>.java
```

The libraries that the components declare in `CODEGENERATION/IMPORTS` are added as dependencies, together with Talend's own libraries and the routines. Studio compiles the class and runs it in a separate JVM.

### Build and export

*Build Job* produces an archive with:

- the compiled job as a jar,
- all libraries from the `IMPORTS` of all components used, in a `lib` folder,
- start scripts (`.sh`, `.bat`) that put all jars on the classpath and call `main()`.

This is why a missing or wrong `IMPORT` often goes unnoticed in Studio (where the jar happens to be on the classpath) and fails only in the exported job with a `NoClassDefFoundError`. Generating the `IMPORTS` from the Maven dependencies, as described in Chapter [8](08-build-tests-maven.md), prevents this.

---

Previous: [5. Connectors](05-connectors.md) · Next: [7. Best practices](07-best-practices.md)
