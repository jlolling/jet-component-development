<!-- translated from de/03-component-structure.md, revision 2026-12-24 -->

# 3. Structure of a component

## 3.1 Folder layout and naming conventions

A component is a folder. The folder name is the component name, and every file in it starts with that name:

```
tReplaceNull/
├── tReplaceNull_java.xml                 descriptor (required)
├── tReplaceNull_begin.javajet            code part "begin"
├── tReplaceNull_main.javajet             code part "main"
├── tReplaceNull_end.javajet              code part "end"
├── tReplaceNull_finally.javajet          code part "finally" (optional, not used here)
├── tReplaceNull_messages.properties      labels (required)
├── tReplaceNull_messages_de.properties   German labels (optional)
├── tReplaceNull_messages_fr.properties   French labels (optional)
├── tReplaceNull_icon32.png               icon, 32 × 32 pixels
└── *.jar                                 libraries (added by the build, see Chapter 8)
```

Rules:

- The name starts with a lower-case `t` followed by a capital letter, by convention (`tReplaceNull`, `tSQLScriptParser`).
- The name must be unique among all components Studio knows, including the built-in ones. Pick a name that cannot clash with a future Talend component.
- Only the code parts the component needs are present. A component without a `_main.javajet` simply has no main part.
- The suffix `_java` in `_java.xml` stands for the Java code generator (older Studio versions also had a Perl generator).

## 3.2 The descriptor `<name>_java.xml`

The descriptor tells Studio everything about the component that is not code: where it appears in the palette, how it can be connected, which settings it has, which libraries it needs and which values it returns.

Here is the descriptor of `tReplaceNull`, shortened:

```xml
<COMPONENT>
  <HEADER PLATEFORM="ALL" SERIAL="" VERSION="1.2" STATUS="ALPHA" COMPATIBILITY="ALL"
          AUTHOR="cimt AG" RELEASE_DATE="20170127" STARTABLE="false"
          HAS_CONDITIONAL_OUTPUTS="false" SCHEMA_AUTO_PROPAGATE="true" DATA_AUTO_PROPAGATE="false">
    <SIGNATURE/>
  </HEADER>
  <FAMILIES>
    <FAMILY>Processing</FAMILY>
  </FAMILIES>
  <DOCUMENTATION>
    <URL>https://github.com/jlolling/talendcomp_tReplaceNull</URL>
  </DOCUMENTATION>
  <CONNECTORS>
    <CONNECTOR CTYPE="FLOW" MAX_INPUT="1" MAX_OUTPUT="1"/>
    <CONNECTOR CTYPE="ITERATE" MAX_OUTPUT="0" MAX_INPUT="0"/>
    <CONNECTOR CTYPE="SUBJOB_OK" MAX_INPUT="1"/>
    <CONNECTOR CTYPE="SUBJOB_ERROR" MAX_INPUT="1"/>
    <CONNECTOR CTYPE="COMPONENT_OK"/>
    <CONNECTOR CTYPE="COMPONENT_ERROR"/>
    <CONNECTOR CTYPE="RUN_IF"/>
  </CONNECTORS>
  <PARAMETERS>
    <PARAMETER NAME="SCHEMA" FIELD="SCHEMA_TYPE" REQUIRED="true" NUM_ROW="1">
      <DEFAULT/>
    </PARAMETER>
    <PARAMETER FIELD="CHECK" NAME="IGNORE_NULL_VALUE_IN_KEYS" NUM_ROW="10">
      <DEFAULT>true</DEFAULT>
    </PARAMETER>
    <PARAMETER NAME="SUBSTITUTIONS" FIELD="TABLE" NUM_ROW="20" NB_LINES="20">
      <ITEMS BASED_ON_SCHEMA="true">
        <ITEM NAME="ENABLED" FIELD="CHECK" VALUE="true"/>
        <ITEM NAME="REPLACEMENT" FIELD="String"/>
      </ITEMS>
    </PARAMETER>
  </PARAMETERS>
  <ADVANCED_PARAMETERS>
    <PARAMETER FIELD="TEXT" NAME="STRING_DEFAULT" NUM_ROW="29" GROUP="DEFAULT_VALUES" REQUIRED="true">
      <DEFAULT>""</DEFAULT>
    </PARAMETER>
    ...
  </ADVANCED_PARAMETERS>
  <CODEGENERATION>
    <IMPORTS/>
  </CODEGENERATION>
  <RETURNS>
    <RETURN NAME="NB_LINE" TYPE="id_Integer" AVAILABILITY="AFTER"/>
  </RETURNS>
</COMPONENT>
```

### HEADER

General properties of the component. The most important attributes:

| Attribute | Meaning |
|---|---|
| `VERSION`, `RELEASE_DATE` | Shown in Studio. Maintained by the build, not by hand (see [8.4](08-build-tests-maven.md#84-the-component-maven-plugin)). |
| `STARTABLE` | `true` if the component can start a subjob, i.e. it can be the first component of a subjob. Input components and standalone components are startable; `tReplaceNull` needs an incoming flow and is not. |
| `HAS_CONDITIONAL_OUTPUTS` | `true` if the component does not fill every output for every row (for example a filter with `FILTER` and `REJECT` outputs). The code generator then wraps the code of each output branch in `if (rowX != null) { ... }`. |
| `SCHEMA_AUTO_PROPAGATE` | Studio copies the input schema to the output schema when a connection is drawn. |
| `DATA_AUTO_PROPAGATE` | Values of input columns are copied to output columns of the same name automatically. |
| `AUTHOR`, `STATUS`, `COMPATIBILITY`, `PLATEFORM` | Informational. `PLATEFORM` is spelled this way in Talend. |

### FAMILIES

The palette folder(s). A component can appear in several families; sub folders are separated by `/`, for example `Databases/PostgreSQL`. The family also decides the Java package of the translator classes (see [6.2](06-template-to-job-code.md#62-step-1-templates-become-translator-classes)).

### DOCUMENTATION

A URL that Studio opens when the user asks for help on the component.

### CONNECTORS

Which connections the component accepts and offers, and how many. This is the topic of Chapter [5](05-connectors.md). In short:

```xml
<CONNECTOR CTYPE="FLOW" MAX_INPUT="1" MAX_OUTPUT="1"/>
```

means: at most one incoming and one outgoing row connection. `MAX_*="0"` forbids the connection. Leaving a limit out means "no limit".

### PARAMETERS and ADVANCED_PARAMETERS

The settings of the component. `PARAMETERS` appear in the *Basic settings* tab, `ADVANCED_PARAMETERS` in the *Advanced settings* tab. Each parameter has:

- `NAME`: the key, used in the templates as `__NAME__` and in the messages file as `NAME.NAME`.
- `FIELD`: the type of input control.
- `NUM_ROW`: the row in the settings tab. Parameters with the same `NUM_ROW` appear side by side.
- optional `REQUIRED`, `GROUP`, `SHOW_IF`, `NOT_SHOW_IF`, `READONLY`, `DEFAULT`.

The most used field types:

| FIELD | UI | Value seen by the template |
|---|---|---|
| `TEXT`, `MEMO`, `MEMO_JAVA`, `MEMO_SQL`, `FILE`, `DIRECTORY`, `PASSWORD` | Text input | A **Java expression** as typed: `"abc"` with quotes, `context.dir`, `42` |
| `CHECK` | Check box | `"true"` or `"false"` |
| `CLOSED_LIST` | Drop-down with fixed values | The `VALUE` of the selected item (not its `NAME`) |
| `COMPONENT_LIST` | Drop-down of components in the job | The unique name, for example `tJSONDocOpen_1` |
| `TABLE` | Table with own columns | `List<Map<String, String>>` via `getObjectValue` |
| `SCHEMA_TYPE` | Schema editor | Read through `node.getMetadataList()` |
| `LABEL` | Plain text | Not used by templates |

A `TABLE` with `BASED_ON_SCHEMA="true"` gets one row per schema column automatically. `tReplaceNull` uses this: each column of the schema gets a row with a check box `ENABLED` and a text field `REPLACEMENT`.

#### SHOW_IF

`SHOW_IF` shows or hides a parameter depending on the values of other parameters:

```xml
<PARAMETER NAME="SCRIPT_FILE" FIELD="FILE" NUM_ROW="10" SHOW_IF="READ_FROM_FILE == 'true'">
```

Conditions can be combined with `and`, `or` and brackets. `SHOW_IF` can only look at other parameters, not at the job.

> **Important:** a hidden parameter keeps its value. If the template reads it without checking the same condition, a hidden setting can still change the generated code. **A parameter hidden by its `SHOW_IF` must have no effect**: the template must check the same condition as the `SHOW_IF`.

`tSQLScriptParser` follows this rule: it reads `SCRIPT_FILE` only if `READ_FROM_FILE` is set:

```jsp
<%  if (readFromFile) { %>
    java.io.File scriptfile_<%=cid%> = new java.io.File(<%=file%>);
    ...
<%  } else { %>
    <%=cid%>.parseScript(<%=sqlScript%>);
<%  } %>
```

### CODEGENERATION / IMPORTS

The libraries (jar files) the generated code needs. Studio adds them to the classpath of every job that uses the component and to the exported job.

```xml
<CODEGENERATION>
  <IMPORTS>
    <IMPORT NAME="jlo-talendcomp-excel" MODULE="jlo-talendcomp-excel-13.5.jar"
            MVN="mvn:de.jlo.talendcomp/jlo-talendcomp-excel/13.5" REQUIRED="true"/>
    ...
  </IMPORTS>
</CODEGENERATION>
```

`tReplaceNull` has an empty list: its generated code uses only the JDK and Talend's own routines. Maintaining this list by hand is error-prone; the Maven plugin generates it from the project dependencies (see [8.4](08-build-tests-maven.md#84-the-component-maven-plugin)).

### RETURNS

Values the component publishes in `globalMap` for other components, for example the number of processed rows:

```xml
<RETURN NAME="NB_LINE" TYPE="id_Integer" AVAILABILITY="AFTER"/>
```

Studio offers them to the user in the *Outline* view and in auto-completion, as `((Integer)globalMap.get("tReplaceNull_1_NB_LINE"))`. The template must actually put the value into `globalMap` under the key `<cid>_<NAME>`: `tReplaceNull_end.javajet` does this with `globalMap.put("<%=cid %>_NB_LINE", ...)`.

`AVAILABILITY` tells the user when the value is valid:

- `AFTER`: after the component has finished (written in the end part).
- `FLOW`: while rows or iterations are processed (written in the begin or main part, for every row or iteration). `tSQLScriptParser` publishes `STATEMENT_SQL` and `STATEMENT_TYPE` this way for every iteration.

## 3.3 Messages, icons and the component cache

### `_messages.properties`

Every parameter, table column, group and return value needs a label. The keys follow the parameter names:

```properties
LONG_NAME=Replaces Null values
HELP=org.talend.help.tReplaceNull
SCHEMA.NAME=Schema
IGNORE_NULL_VALUE_IN_KEYS.NAME=Ignore null value in key columns
SUBSTITUTIONS.NAME=Columns
SUBSTITUTIONS.ITEM.ENABLED=Replace Null
SUBSTITUTIONS.ITEM.REPLACEMENT=Replace with
DEFAULT_VALUES.NAME=Default values for types
STRING_DEFAULT.NAME=String
NB_LINE.NAME=Number of line
```

| Key | Used for |
|---|---|
| `LONG_NAME` | Tool tip in the palette. Required; the Maven plugin checks it. |
| `<PARAM>.NAME` | Label of a parameter |
| `<TABLE>.ITEM.<COLUMN>` | Header of a table column |
| `<GROUP>.NAME` | Title of a parameter group |
| `<RETURN>.NAME` | Label of a return value |
| `<PARAM>.ITEM.<ITEM>` | Label of a `CLOSED_LIST` item |

Translations are separate files with the language code: `_messages_de.properties`, `_messages_fr.properties`. Studio uses the one that matches its UI language and falls back to the default file.

### Icon

`<name>_icon32.png`, 32 × 32 pixels, shown in the palette and in the job. Keep the original image source (for example `.psd` or `.xcf`) in the project, outside the component folder.

### The component cache

Studio reads the components when it starts and keeps them in a cache. After changing a component:

- **Descriptor or messages changed:** Studio must reload the components. Restart Studio, or use the reload function of your Studio version (in many versions *Ctrl+Shift+F3*).
- **Templates changed:** Studio must translate the templates again. This happens with the reload, but the translated classes are also cached in the workspace (see [6.2](06-template-to-job-code.md#62-step-1-templates-become-translator-classes)). If Studio keeps using old code, delete the `.JETEmitters` folder in the workspace while Studio is closed.

---

Previous: [2. JET](02-jet-code-generator.md) · Next: [4. The code parts](04-code-parts.md)
