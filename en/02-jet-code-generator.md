<!-- translated from de/02-jet-code-generator.md, revision 2026-12-24 -->

# 2. JET: a template-based Java code generator

## 2.1 Code that writes code

JET (Java Emitter Templates) is a template engine from the Eclipse Modeling Framework (EMF). A JET template looks a little like a JSP page: plain text mixed with Java code. The difference is what it produces. A JSP produces HTML for a browser; a Talend JET template produces **Java source code** for a job.

A JET template is not interpreted. It is first **translated into a Java class** (in Talend called a *translator*), and that class is compiled. Calling its `generate(...)` method returns the generated text.

```mermaid
flowchart LR
    T["tReplaceNull_end.javajet<br/>(template)"] -->|JET translation| G["TReplaceNullEndJava.java<br/>(translator class)"]
    G -->|javac in Studio| C[TReplaceNullEndJava.class]
    C -->|"generate(node)"| J["Java code for one<br/>component instance"]
    J --> K[Job class]
```

This gives two moments in time that must always be kept apart:

| | Generation time | Runtime |
|---|---|---|
| When | Studio builds the job's source code | The job runs (in Studio, on a server, in a container) |
| Where | Inside Studio | In the job's JVM |
| What runs | The code inside `<% %>` in the templates | The code the templates generated |
| What it can access | The job design: components, settings, schemas, connections | Data, files, databases, `globalMap`, context variables |

## 2.2 JET syntax

Talend component templates have the file extension `.javajet`. They use four constructs.

### Directive `<%@ jet ... %>`

Every template starts with a `jet` directive. In a component it usually lists only the imports that the **generator code** needs:

```jsp
<%@ jet
    imports="
        org.talend.core.model.process.INode
        org.talend.core.model.process.ElementParameterParser
        org.talend.designer.codegen.config.CodeGeneratorArgument
        java.util.List
    "
%>
```

The JET standard also knows the attributes `package` and `class`. Component templates leave them out: Studio chooses the package and the class name itself (see [6.2](06-template-to-job-code.md#62-step-1-templates-become-translator-classes)). The framework templates of Studio use them, and they also use a Talend extension, `skeleton="..."`, which merges a file with shared helper methods into the translator class.

### Scriptlet `<% ... %>`

Java code that runs **at generation time**. It decides what is generated: it reads settings, loops over schema columns, checks connections.

### Expression `<%= ... %>`

A Java expression evaluated **at generation time**. Its value is written into the output. This is how names and settings get into the generated code.

### Template text

Everything outside `<% %>` is copied unchanged into the output. This is the code that will **run** in the job.

### A complete small example

The end part of `tReplaceNull` (`tReplaceNull_end.javajet`):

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

For a component instance named `tReplaceNull_1`, the output is:

```java
globalMap.put("tReplaceNull_1_NB_LINE",nb_line_tReplaceNull_1);
```

### Including other files

`<%@ include file="..." %>` pastes another template file into the current one before translation. Studio's own components use it for shared code such as logging helpers. Use it with care in custom components: the included file must be found at the path given, and test tools such as `mock-talend-javajet` do not support it (see [8.6](08-build-tests-maven.md#86-testing-the-jet-templates-without-studio)).

## 2.3 Two levels of Java in one file

The main difficulty of JET is that one file contains **two Java programs mixed together**: the generator (inside `<% %>`) and the generated code (outside). Both are Java, both use `if` and `for`, and both may use similar names.

Look at this extract from `tReplaceNull_begin.javajet`:

```jsp
<%  for (int columnIndex = 0; columnIndex < listColumns.size(); columnIndex++) {
        IMetadataColumn column = listColumns.get(columnIndex);
        String columnName = column.getLabel();
        ...
        if (enabled) {
            if ("String".equals(javaType)) { %>
            output_row.<%=columnName%> = (String) coalesce(input_row.<%=columnName%>, <%=columnDefaultValue%>, <%=schemaDefaultValue%>, <%=typeDefaultValue%>);
<%          } else if ("Integer".equals(javaType)) { %>
            ...
<%      }
    } %>
```

- The `for` loop runs **once at generation time**. It produces **one line of code per column**. The generated job does not contain a loop here.
- `columnName` is a generator variable. In the generated code it is replaced by the real column name, for example `output_row.customer_name = ...`.
- `output_row` and `coalesce(...)` exist only in the generated code.

### Telling the levels apart

- Read the `<% %>` parts as "the program that writes" and everything else as "what gets written".
- Use different naming styles: Talend templates commonly use plain names in the generator (`cid`, `columnName`) and `<%=cid%>` suffixes for every variable in the generated code (`nb_line_<%=cid%>`).
- Keep the generator code at the top of the template where possible: read all settings first, then write the output.
- When in doubt, look at the generated code (Studio: *Code* tab of the job).

### Common mistakes

| Mistake | Effect | Fix |
|---|---|---|
| A generator variable is used in template text without `<%= %>` | The variable name appears literally in the job code, which then fails to compile | Write `<%=name%>` |
| A Java string is emitted without quotes | `String s = Hello;` in the job | Emit quotes in the template text: `"<%=value%>"`, but only for fixed text, see below |
| A setting of type `TEXT` is put in quotes | `"\"abc\""` or `"context.file"` instead of the value | Text fields already contain a Java expression (`"abc"`, `context.file`); insert them **without** extra quotes |
| A `}` is opened in one `<% %>` block and the template text between two blocks is unbalanced | JET compile error or code in the wrong branch | Keep generator braces and generated braces visibly apart; comment long blocks (`<% } // for columns %>`) |
| A generated variable has no `cid` suffix | Two instances of the component in one subjob produce "duplicate variable" errors | Always suffix: `nb_line_<%=cid%>` |
| `%>` inside a Java string in template text | JET ends the scriptlet early | Avoid the sequence or split it: `"%" + ">"` |

The plugin used in Chapter 8 checks that `<%` and `%>` are balanced, which finds the last category of errors before Studio does.

## 2.4 The generator's view of the job

Each template receives one object, `argument`. For component templates it is a `CodeGeneratorArgument`, and its `getArgument()` returns the **node**: the component instance in the job, of type `INode`.

```java
CodeGeneratorArgument codeGenArgument = (CodeGeneratorArgument) argument;
INode node = (INode) codeGenArgument.getArgument();
String cid = node.getUniqueName();      // e.g. "tReplaceNull_1"
```

Through the node the generator can read everything the user set up in the job:

| Information | Access |
|---|---|
| Unique name of the instance | `node.getUniqueName()` |
| A parameter value (as text) | `ElementParameterParser.getValue(node, "__PARAM_NAME__")` |
| A table parameter | `(List<Map<String, String>>) ElementParameterParser.getObjectValue(node, "__TABLE_NAME__")` |
| The schema(s) | `node.getMetadataList()` → `IMetadataTable` → `getListColumns()` |
| Incoming connections | `node.getIncomingConnections()` |
| Outgoing connections | `node.getOutgoingSortedConnections()`, `node.getOutgoingConnections(EConnectionType.FLOW_MAIN)` |
| The name of a row connection | `connection.getName()`, e.g. `row1` |
| The job | `node.getProcess()` |

Parameter names are written with two underscores on each side: the parameter `IGNORE_NULL_VALUE_IN_KEYS` from the descriptor is read as `"__IGNORE_NULL_VALUE_IN_KEYS__"`.

The values come back as the user typed them. A check box returns `"true"` or `"false"`. A text field returns a **Java expression**: `"abc"` including the quotes, or `context.inputDir + "/file.txt"`. This is why text values are inserted into the generated code without extra quotes.

Appendix [B](appendix-b-api-reference.md) lists the most important methods.

## 2.5 Debugging templates

Errors in templates appear at two different moments, and they look very different.

### Errors at generation time

If the translator class of a template does not compile, or throws an exception, Studio cannot generate that part. The job's code then contains a message instead of the code:

```
The begin part of tMyComponent_1 compile with error, it can't generate any code, please check and correct it.
```

This text comes from Studio's `default_template.javajet`. The real error is in the Studio log (*Window → Show View → Error Log*, or the `.log` file in the workspace's `.metadata` folder).

### Errors in the generated code

If the template works but writes wrong Java, the job does not compile. Studio marks the error in the *Code* tab of the job. Search there for the comments that Studio puts around each part:

```java
/**
 * [tReplaceNull_1 main ] start
 */
...
/**
 * [tReplaceNull_1 main ] stop
 */
```

With these markers you can find the code of one component and one part quickly, and compare it with the template.

### Finding errors earlier

Both kinds of errors can be found without starting Studio, in a unit test: Chapter [8.6](08-build-tests-maven.md#86-testing-the-jet-templates-without-studio) shows how `mock-talend-javajet` translates, compiles and runs templates in a normal Maven build.

---

Previous: [1. Introduction](01-introduction.md) · Next: [3. Structure of a component](03-component-structure.md)
