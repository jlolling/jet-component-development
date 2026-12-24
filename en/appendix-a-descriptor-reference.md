<!-- translated from de/appendix-a-descriptor-reference.md, revision 2026-12-24 -->

# Appendix A: Descriptor XML reference

Reference of the elements and attributes of `<name>_java.xml` used in this guide. The descriptor format has more elements (mostly for special Studio components); the ones here cover what custom components normally need.

## Overall structure

```xml
<COMPONENT>
  <HEADER .../>
  <FAMILIES>...</FAMILIES>
  <DOCUMENTATION>...</DOCUMENTATION>
  <CONNECTORS>...</CONNECTORS>
  <PARAMETERS>...</PARAMETERS>
  <ADVANCED_PARAMETERS>...</ADVANCED_PARAMETERS>
  <CODEGENERATION>...</CODEGENERATION>
  <RETURNS>...</RETURNS>
</COMPONENT>
```

## HEADER

| Attribute | Values | Meaning |
|---|---|---|
| `VERSION` | text | Component version. Set by the Maven plugin from the project version. |
| `RELEASE_DATE` | `yyyyMMdd` | Release date. Set by the Maven plugin. |
| `STATUS` | e.g. `ALPHA`, `BETA`, `RELEASE` | Informational |
| `AUTHOR` | text | Informational |
| `STARTABLE` | `true`/`false` | Can start a subjob |
| `HAS_CONDITIONAL_OUTPUTS` | `true`/`false` | Not every output is filled for every row; Studio wraps branches in `if (rowX != null)` |
| `SCHEMA_AUTO_PROPAGATE` | `true`/`false` | Copy the input schema to the output when connecting |
| `DATA_AUTO_PROPAGATE` | `true`/`false` | Copy values of same-named columns automatically |
| `COMPATIBILITY` | `ALL` … | Operating systems |
| `PLATEFORM` | `ALL` … | (Spelled this way in Talend) |
| `SERIAL` | text | Unused, may be empty |

`HEADER` contains an (empty) `<SIGNATURE/>` element.

## FAMILIES

```xml
<FAMILIES>
  <FAMILY>Databases/PostgreSQL</FAMILY>
  <FAMILY>ELT</FAMILY>
</FAMILIES>
```

One or more palette folders; sub folders separated by `/`. The first family decides the package of the translator classes.

## DOCUMENTATION

```xml
<DOCUMENTATION>
  <URL>https://github.com/jlolling/talendcomp_tReplaceNull</URL>
</DOCUMENTATION>
```

## CONNECTORS / CONNECTOR

| Attribute | Meaning |
|---|---|
| `CTYPE` | Type: `FLOW`, `LOOKUP`, `MERGE`, `ITERATE`, `SUBJOB_OK`, `SUBJOB_ERROR`, `COMPONENT_OK`, `COMPONENT_ERROR`, `RUN_IF`, `TABLE`, `TABLE_REF`, `ROWS_END` |
| `NAME` | Name of an additional connector of the same type, e.g. `REJECT`, `FILTER` |
| `MIN_INPUT`, `MAX_INPUT` | Number of incoming connections allowed; no attribute = no limit; `0` = not allowed |
| `MIN_OUTPUT`, `MAX_OUTPUT` | Number of outgoing connections allowed |
| `LINE_STYLE` | Line style of the connection (`2` = dashed) |
| `COLOR` | Colour as hex RGB, e.g. `FF0000` |
| `BASE_SCHEMA` | The connector takes its schema from the connector named here |

See Chapter [5](05-connectors.md).

## PARAMETERS, ADVANCED_PARAMETERS / PARAMETER

| Attribute | Meaning |
|---|---|
| `NAME` | Key of the parameter. In templates `__NAME__`, in messages `NAME.NAME` |
| `FIELD` | Type of the input control, see below |
| `NUM_ROW` | Row in the settings tab; same row = side by side |
| `REQUIRED` | `true`: Studio marks the component if the field is empty |
| `GROUP` | Name of a group; the group label comes from `<GROUP>.NAME` in the messages |
| `SHOW_IF`, `NOT_SHOW_IF` | Condition on other parameters, e.g. `(READ_FROM_FILE == 'true') and (MODE == 'FAST')` |
| `READONLY` | `true`: shown but not editable |
| `NB_LINES` | Height of tables and memo fields |
| `COLOR` | Text colour of a `LABEL` (`r;g;b`) |
| `FILTER` | For `COMPONENT_LIST`: which component types are offered |

### Child elements

```xml
<PARAMETER NAME="MODE" FIELD="CLOSED_LIST" NUM_ROW="5">
  <ITEMS DEFAULT="FAST">
    <ITEM NAME="FAST" VALUE="FAST"/>
    <ITEM NAME="SAFE" VALUE="SAFE"/>
  </ITEMS>
</PARAMETER>

<PARAMETER NAME="TIMEOUT" FIELD="TEXT" NUM_ROW="6">
  <DEFAULT>60</DEFAULT>
</PARAMETER>
```

- `DEFAULT`: default value. A `DEFAULT` element may carry an `IF` condition; the first matching one applies.
- `ITEMS` / `ITEM`: entries of a `CLOSED_LIST`, or columns of a `TABLE`. `ITEMS DEFAULT` names the default item of a list. For a table, `BASED_ON_SCHEMA="true"` creates one row per schema column; each `ITEM` is a column with its own `FIELD` (`CHECK`, `TEXT`, `CLOSED_LIST` …) and optional `VALUE` as default.

### Field types

| FIELD | Control | Value via `ElementParameterParser` |
|---|---|---|
| `TEXT` | Single-line text | Java expression as typed |
| `MEMO`, `MEMO_JAVA`, `MEMO_SQL` | Multi-line text, with syntax colouring for Java/SQL | Java expression as typed |
| `PASSWORD` | Hidden text | Java expression (encrypted in the job file) |
| `FILE`, `DIRECTORY` | Text with file/folder chooser | Java expression |
| `CHECK` | Check box | `"true"` / `"false"` |
| `CLOSED_LIST` | Drop-down | `VALUE` of the selected item |
| `OPENED_LIST` | Drop-down that also accepts free text | The value |
| `COMPONENT_LIST` | Drop-down of job components | Unique name of the selected component |
| `COLUMN_LIST`, `PREV_COLUMN_LIST` | Drop-down of the component's / previous component's columns | Column name |
| `TABLE` | Table | `List<Map<String, String>>` via `getObjectValue` |
| `SCHEMA_TYPE` | Schema editor | Via `node.getMetadataList()` |
| `ENCODING_TYPE` | Encoding chooser | Java expression |
| `LABEL` | Text only | – |

## CODEGENERATION / IMPORTS / IMPORT

```xml
<CODEGENERATION>
  <IMPORTS>
    <IMPORT NAME="poi" MODULE="poi-4.1.2.jar" MVN="mvn:org.apache.poi/poi/4.1.2" REQUIRED="true"/>
  </IMPORTS>
</CODEGENERATION>
```

| Attribute | Meaning |
|---|---|
| `NAME` | Name of the library |
| `MODULE` | File name of the jar |
| `MVN` | Maven coordinates, `mvn:groupId/artifactId/version` |
| `REQUIRED` | `true`: the jar is always needed |

Generated by the Maven plugin (Chapter [8.4](08-build-tests-maven.md#84-the-component-maven-plugin)).

## RETURNS / RETURN

```xml
<RETURNS>
  <RETURN NAME="NB_LINE" TYPE="id_Integer" AVAILABILITY="AFTER"/>
  <RETURN NAME="STATEMENT_SQL" TYPE="id_String" AVAILABILITY="FLOW"/>
</RETURNS>
```

| Attribute | Meaning |
|---|---|
| `NAME` | Name; the `globalMap` key is `<cid>_<NAME>` |
| `TYPE` | Talend type: `id_String`, `id_Integer`, `id_Long`, `id_Boolean`, `id_Date`, `id_Object` … |
| `AVAILABILITY` | `AFTER`: valid after the component finished; `FLOW`: valid during rows/iterations |

The label comes from `<NAME>.NAME` in the messages. The template must write the value.

---

Back to [contents](README.md)
