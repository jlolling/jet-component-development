<!-- translated from de/05-connectors.md, revision 2026-12-24 -->

# 5. Connectors and where they act in the job

## 5.1 Overview

A connector is a type of connection a component accepts or offers. The descriptor declares them in `CONNECTORS` (see [3.2](03-component-structure.md#connectors)); Studio lets the user draw only connections that are declared there, and only as many as the limits allow.

There are two families:

- **Row connectors** carry data, row by row: `FLOW` (main, reject, filter …), `LOOKUP`, `MERGE`. Components connected this way belong to the **same subjob** and their code is nested inside each other (see [4.6](04-code-parts.md#46-the-nesting-of-a-flow)).
- **Trigger connectors** carry no data. They decide **when** another part of the job runs: `ITERATE`, `SUBJOB_OK`, `SUBJOB_ERROR`, `COMPONENT_OK`, `COMPONENT_ERROR`, `RUN_IF`.

An important point for component developers: **the code for trigger connections is not written by your templates.** Studio's framework templates generate it around your code. Your component only has to declare which triggers it allows. This chapter explains where Studio puts that code, because it decides when your begin, main, end and finally parts run.

### Connector types

| `CTYPE` in the descriptor | Name in Studio | `EConnectionType` in the API | Family |
|---|---|---|---|
| `FLOW` | Main / Row | `FLOW_MAIN` | Row |
| `FLOW` with `NAME="REJECT"`, `NAME="FILTER"` … | Reject, Filter … | `FLOW_MAIN` (connector name `REJECT` …) | Row |
| `LOOKUP` | Lookup | `FLOW_REF` | Row |
| `MERGE` | Merge | `FLOW_MERGE` | Row |
| `TABLE`, `TABLE_REF` | ELT links | `TABLE`, `TABLE_REF` | ELT only |
| `ITERATE` | Iterate | `ITERATE` | Trigger |
| `SUBJOB_OK` | OnSubjobOk | `ON_SUBJOB_OK` | Trigger |
| `SUBJOB_ERROR` | OnSubjobError | `ON_SUBJOB_ERROR` | Trigger |
| `COMPONENT_OK` | OnComponentOk | `ON_COMPONENT_OK` | Trigger |
| `COMPONENT_ERROR` | OnComponentError | `ON_COMPONENT_ERROR` | Trigger |
| `RUN_IF` | Run if | `RUN_IF` | Trigger |
| `ROWS_END` | (internal, for virtual components) | `ON_ROWS_END` | Trigger |

### Limits

```xml
<CONNECTOR CTYPE="FLOW" MIN_INPUT="1" MAX_INPUT="1" MIN_OUTPUT="0" MAX_OUTPUT="1"/>
```

| Attribute | Meaning |
|---|---|
| `MIN_INPUT`, `MAX_INPUT` | How many connections of this type may end at the component |
| `MIN_OUTPUT`, `MAX_OUTPUT` | How many may start at the component |
| no attribute | No limit |
| `0` | Not allowed in this direction |

For triggers, the input side matters too. `SUBJOB_OK` with `MAX_INPUT="1"` means the component can be the target of an OnSubjobOk, i.e. it can start a subjob. A component that cannot start a subjob (`STARTABLE="false"`) will not accept it anyway.

Most components declare the full set of triggers, as `tReplaceNull` does:

```xml
<CONNECTOR CTYPE="FLOW" MAX_INPUT="1" MAX_OUTPUT="1"/>
<CONNECTOR CTYPE="ITERATE" MAX_OUTPUT="0" MAX_INPUT="0"/>
<CONNECTOR CTYPE="SUBJOB_OK" MAX_INPUT="1"/>
<CONNECTOR CTYPE="SUBJOB_ERROR" MAX_INPUT="1"/>
<CONNECTOR CTYPE="COMPONENT_OK"/>
<CONNECTOR CTYPE="COMPONENT_ERROR"/>
<CONNECTOR CTYPE="RUN_IF"/>
```

`ITERATE` is forbidden here in both directions: a component in the middle of a flow can neither drive an iteration nor be iterated.

## 5.2 Row connectors

### FLOW: the main row connection

The main flow is the normal input and output of a component. In the generated code each row connection is a variable named like the connection (`row1`, `row2` …) of a generated class `<name>Struct` with one public field per schema column.

A template finds the names through the node:

```java
// incoming main flow
List<? extends IConnection> inConns = node.getIncomingConnections();
String incomingConnName = inConns.get(0).getName();            // "row3"

// outgoing data connections, sorted as Studio shows them
for (IConnection conn : node.getOutgoingSortedConnections()) {
    if (conn.getLineStyle().hasConnectionCategory(IConnectionCategory.DATA)) {
        String outgoingConnName = conn.getName();                 // "row2"
    }
}
```

Check for `IConnectionCategory.DATA`: the list of outgoing connections also contains triggers.

### Named row connectors: REJECT, FILTER and others

A component can offer more than one row output. Each additional output is a `FLOW` connector with its own `NAME`:

```xml
<!-- tJSONDocInputStream -->
<CONNECTOR CTYPE="FLOW" MIN_INPUT="0" MAX_INPUT="0" MIN_OUTPUT="0" MAX_OUTPUT="1"/>
<CONNECTOR NAME="REJECT" CTYPE="FLOW" MAX_INPUT="0" MAX_OUTPUT="1" LINE_STYLE="2" COLOR="FF0000"/>
```

```xml
<!-- Studio's tFilterRow -->
<CONNECTOR CTYPE="FLOW" MAX_OUTPUT="0" MAX_INPUT="1" />
<CONNECTOR NAME="FILTER" CTYPE="FLOW" MAX_OUTPUT="1" COLOR="086438" BASE_SCHEMA="FLOW" />
<CONNECTOR NAME="REJECT" CTYPE="FLOW" MAX_OUTPUT="1" LINE_STYLE="2" COLOR="f36300" BASE_SCHEMA="FLOW" />
```

| Attribute | Meaning |
|---|---|
| `NAME` | Name of the output, shown in the context menu when the user draws a connection |
| `LINE_STYLE`, `COLOR` | How the connection is drawn (`2` = dashed) |
| `BASE_SCHEMA` | The output takes its schema from the connector named here |

The template tells the outputs apart by the connector name:

```java
for (IConnection conn : node.getOutgoingSortedConnections()) {
    if ("REJECT".equals(conn.getConnectorName())) {
        rejectConnName = conn.getName();
    } else if (conn.getLineStyle().hasConnectionCategory(IConnectionCategory.DATA)) {
        mainConnName = conn.getName();
    }
}
```

A component with several outputs fills only some of them for each row. It sets the others to `null` and declares `HAS_CONDITIONAL_OUTPUTS="true"`, so that Studio wraps each branch in `if (rowX != null)` (see [4.6](04-code-parts.md#conditional-outputs)).

### LOOKUP and MERGE

- `LOOKUP` (`FLOW_REF`) is a second input that is read completely **before** the main flow starts, for example the lookup tables of `tMap`. Studio generates the lookup flow as its own subjob that runs first. Custom components rarely need this.
- `MERGE` (`FLOW_MERGE`) joins several flows into one output, as in `tUnite`.

### Schemas

The schema of the component (parameter of type `SCHEMA_TYPE`) is read through the node:

```java
List<IMetadataTable> metadatas = node.getMetadataList();
IMetadataTable metadata = metadatas.get(0);
for (IMetadataColumn column : metadata.getListColumns()) {
    String name = column.getLabel();             // field name in rowXStruct
    String talendType = column.getTalendType();  // e.g. "id_String"
    boolean nullable = column.isNullable();
    boolean key = column.isKey();
    String pattern = column.getPattern();        // date pattern, e.g. "\"dd-MM-yyyy\""
}
```

The schema of a connection is available as `connection.getMetadataTable()`. For a component with one schema both are the same; for components with several outputs, each connection carries the schema of its connector.

## 5.3 ITERATE

`ITERATE` runs the connected components **once per iteration**. The iterating component opens a loop in its begin part and closes it in its end part; Studio generates the complete code of the iterated components **inside** that loop, in the **same subjob method**.

The job `sqlscript_parser_scenario`:

```mermaid
flowchart LR
    P[tSQLScriptParser_1] -->|Iterate| J["tJava_1"]
    J -->|"If: type != query"| R[tPostgresqlRow_1]
    J -->|"If: type == query"| I[tPostgresqlInput_1] -->|row1| L[tLogRow_1]
```

The generated code, shortened:

```java
/** [tSQLScriptParser_1 begin ] start */
de.jlo.talendcomp.dbtools.parser.SQLParser tSQLScriptParser_1 = new de.jlo.talendcomp.dbtools.parser.SQLParser();
...
tSQLScriptParser_1.parseScript("update mytable set somefield=1; call my_procedure();");
...
int count_tSQLScriptParser_1 = tSQLScriptParser_1.getStatementCount();
globalMap.put("tSQLScriptParser_1_STATEMENT_COUNT", count_tSQLScriptParser_1);
for (int i_tSQLScriptParser_1 = 0; i_tSQLScriptParser_1 < count_tSQLScriptParser_1; i_tSQLScriptParser_1++) {
    globalMap.put("tSQLScriptParser_1_STATEMENT_INDEX", i_tSQLScriptParser_1);
    globalMap.put("tSQLScriptParser_1_STATEMENT_SQL", tSQLScriptParser_1.getStatementSQLAt(i_tSQLScriptParser_1));
    globalMap.put("tSQLScriptParser_1_STATEMENT_TYPE", tSQLScriptParser_1.getStatementTypeAt(i_tSQLScriptParser_1));

    /** [tSQLScriptParser_1 main ] start */
    ...
        /** [tJava_1 begin ] start */  ...
        /** [tJava_1 main ] start */   ...
        /** [tJava_1 end ] start */
        ...
        if ("query".equals(((String)globalMap.get("tSQLScriptParser_1_STATEMENT_TYPE"))) == false) {
            tPostgresqlRow_1Process(globalMap);
        }
        if ("query".equals(((String)globalMap.get("tSQLScriptParser_1_STATEMENT_TYPE")))) {
            tPostgresqlInput_1Process(globalMap);
        }
    ...
/** [tSQLScriptParser_1 end ] start */
} // close for loop
```

Points to note:

- `tJava_1` runs its begin, main **and** end parts in every iteration. A component that is iterated must expect this: everything it opens in begin it should close in end.
- The iterated components see the per-iteration values through `globalMap`. This is why an iterating component publishes its values as `RETURNS` with `AVAILABILITY="FLOW"` and writes them at the start of each loop pass, as `tSQLScriptParser` does.
- The loop is closed by the end part of the iterating component. Its own end-part code after the closing brace runs once, after the last iteration.

### Declaring ITERATE

```xml
<!-- tSQLScriptParser: drives iterations, can also be iterated itself -->
<CONNECTOR CTYPE="ITERATE" MAX_INPUT="1"/>
```

| Declaration | Meaning |
|---|---|
| `MAX_OUTPUT="0"` | The component cannot drive an iteration |
| `MAX_INPUT="0"` | The component cannot be iterated |
| no limit on output | The component can drive iterations |

Only components that actually open a loop in begin and close it in end should allow an outgoing `ITERATE`.

### Parallel iteration

The user can enable *parallel execution* on an Iterate connection. Studio then runs each iteration in a thread pool. In the job `test_tPostgresqlTableTransfer_parallel`, the begin part of `tLoop_1` gets this extra code from Studio:

```java
TalendThreadPool mtp_tPostgresqlConnection_2 = new TalendThreadPool(8);
```

and its end part waits for all threads before continuing:

```java
mtp_tPostgresqlConnection_2.waitForEndOfQueue();
```

For a component developer this means: a component that may be iterated in parallel must not share state between instances through static fields or fixed `globalMap` keys without the `cid`. Several iterations run the same generated code at the same time.

## 5.4 Subjob triggers: OnSubjobOk and OnSubjobError

Each subjob becomes its own method, named after its first component: `tJSONDocOpen_1Process(globalMap)`. Subjob triggers connect these methods.

### OnSubjobOk

The job `test_tJSONDocOutput_null_empty` has three subjobs in a chain:

```mermaid
flowchart TB
    O[tJSONDocOpen_1] -->|OnSubjobOk| F[tFixedFlowInput_1]
    F -->|row1| W[tJSONDocOutput_1]
    F -->|OnSubjobOk| S[tJSONDocSave_1]
```

The generated method of the second subjob, shortened:

```java
public void tFixedFlowInput_1Process(final java.util.Map<String, Object> globalMap) throws TalendException {
    globalMap.put("tFixedFlowInput_1_SUBPROCESS_STATE", 0);
    String currentComponent = "";
    java.util.Map<String, Object> resourceMap = new java.util.HashMap<String, Object>();
    try {
        ...
        /** [tJSONDocOutput_1 begin ] start */  ...
        /** [tFixedFlowInput_1 begin ] start */ ...    // opens the loop
            /** [tFixedFlowInput_1 main ] start */ ...
            /** [tJSONDocOutput_1 main ] start */ ...
        /** [tFixedFlowInput_1 end ] start */ ...      // closes the loop
        /** [tJSONDocOutput_1 end ] start */ ...
        ...
        tJSONDocSave_1Process(globalMap);              // <-- OnSubjobOk
    } catch (java.lang.Exception e) {
        TalendException te = new TalendException(e, currentComponent, globalMap);
        throw te;
    } finally {
        /** [tFixedFlowInput_1 finally ] start */ ...
        /** [tJSONDocOutput_1 finally ] start */ ...
    }
    globalMap.put("tFixedFlowInput_1_SUBPROCESS_STATE", 1);
}
```

The call of the next subjob is the **last statement in the `try` block**, after all end parts. Two consequences:

1. The next subjob runs only if the current one did not throw.
2. The next subjob runs **before** the finally parts of the current one. In a chain of subjobs, the method calls nest: when `tJSONDocSave_1` runs, the methods of both earlier subjobs are still on the call stack, and their finally parts run only afterwards, in reverse order. Resources that are closed only in a finally part stay open until the whole chain has finished. Close resources in the end part when everything went well, and use finally only as a safety net.

### OnSubjobError

If a subjob fails, its exception travels up to the method that started the chain, the job's main method (`runJobInTOS`). There it is caught, and Studio's error handling calls a method generated for the failing component, `<cid>_error(...)`, which in turn calls `<subjob start>_onSubJobError(...)`. This last method calls the target of the OnSubjobError connection:

```java
public void tJSONDocOpen_1_onSubJobError(Exception exception, String errorComponent,
        final java.util.Map<String, Object> globalMap) throws TalendException {
    ...
    // one call per OnSubjobError connection of this subjob
    <target>Process(globalMap);
}
```

So the OnSubjobError target runs **after** the failed subjob has been left, including its finally parts. Without an OnSubjobError (or OnComponentError) connection, the job ends with status failure.

## 5.5 Component triggers: OnComponentOk and OnComponentError

### OnComponentOk

OnComponentOk starts a new subjob **right after the end part of one component**, not after the whole subjob. Studio generates the call directly behind the component's end part.

In the job `test_tPostgresqlTableTransfer_parallel`:

```mermaid
flowchart LR
    L[tLoop_1] -->|Iterate| C2["tPostgresqlConnection_2<br/>(source)"]
    C2 -->|OnComponentOk| C3["tPostgresqlConnection_3<br/>(target)"]
    C3 -->|OnSubjobOk| T[tPostgresqlTableTransfer_1]
```

the end part of `tPostgresqlConnection_2` becomes:

```java
/** [tPostgresqlConnection_2 end ] start */
currentComponent="tPostgresqlConnection_2";
ok_Hash.put("tPostgresqlConnection_2", true);
end_Hash.put("tPostgresqlConnection_2", System.currentTimeMillis());

tPostgresqlConnection_3Process(globalMap);     // <-- OnComponentOk
/** [tPostgresqlConnection_2 end ] stop */
```

Because `tPostgresqlConnection_2` is iterated by `tLoop_1`, this call happens **in every iteration**, and with it the subjob `tPostgresqlConnection_3` and its OnSubjobOk successor `tPostgresqlTableTransfer_1`.

Compared with OnSubjobOk:

| | OnSubjobOk | OnComponentOk |
|---|---|---|
| Starts from | The first component of a subjob | Any component |
| When | After all end parts of the subjob | Directly after the end part of this component |
| Inside an iteration | Called once, after the subjob (including all iterations) | Called once per iteration if the component is iterated |
| Other components of the current subjob | Have all finished their end parts | Components after this one have not run their end parts yet |

### OnComponentError

If an exception happens while a component with an OnComponentError connection runs, Studio's error handling (the same path as for OnSubjobError) calls the target subjob instead of the subjob error handling:

```java
public void tMyComponent_1_error(Exception exception, String errorComponent,
        final java.util.Map<String, Object> globalMap) throws TalendException {
    ...
    errorCode = null;
    <target>Process(globalMap);                 // OnComponentError target
    if (!"failure".equals(status)) {
        status = "end";
    }
    ...
}
```

The status is reset: a handled error does not make the job fail. This is the reason why `currentComponent = "<cid>";` at the start of every part matters: it decides which component's error handler runs.

## 5.6 RunIf

A RunIf connection carries a Java condition written by the user. Studio evaluates it **after the end part** of the source component, at the same spot as OnComponentOk. From `sqlscript_parser_scenario`:

```java
/** [tJava_1 end ] start */
currentComponent="tJava_1";
ok_Hash.put("tJava_1", true);
end_Hash.put("tJava_1", System.currentTimeMillis());

if ("query".equals(((String)globalMap.get("tSQLScriptParser_1_STATEMENT_TYPE"))) == false) {
    tPostgresqlRow_1Process(globalMap);
}
if ("query".equals(((String)globalMap.get("tSQLScriptParser_1_STATEMENT_TYPE")))) {
    tPostgresqlInput_1Process(globalMap);
}
/** [tJava_1 end ] stop */
```

Since `tJava_1` is iterated, both conditions are evaluated in every iteration.

For component developers RunIf is the reason why return values must be written **before or in the end part**: a condition like `((Integer)globalMap.get("tMyComponent_1_NB_LINE")) > 0` is evaluated right after the end part. A value written in the finally part would come too late.

## 5.7 Summary

| Connector | Code generated by | Position in the generated code | Runs |
|---|---|---|---|
| `FLOW` | Your templates (main parts) + Studio (row structs, branches) | Nested in the loop of the input component | Once per row |
| `ITERATE` | Your begin/end (loop) + Studio | The iterated components inside the loop of the iterating one, same method | Once per iteration |
| `SUBJOB_OK` | Studio | Last statement in the `try` of the subjob method, before the finally parts | After the subjob succeeded |
| `SUBJOB_ERROR` | Studio | `<start>_onSubJobError()`, called from the job's error handling | After the subjob failed and was left |
| `COMPONENT_OK` | Studio | Directly after the component's end part | After the component finished, once per iteration if iterated |
| `COMPONENT_ERROR` | Studio | `<cid>_error()`, called from the job's error handling | After the component failed |
| `RUN_IF` | Studio | Directly after the component's end part, inside `if (condition)` | After the component finished, if the condition is true |

What this means for writing components:

- Write return values in begin (`FLOW` availability) or end (`AFTER` availability), never only in finally.
- Close resources in end on success. Use finally as a safety net for errors.
- Expect that a component may run several times in one job run (iteration, OnComponentOk inside a loop) and possibly in parallel.
- Set the connector limits so that Studio prevents setups your templates cannot handle.

## 5.8 The complete picture of one job

The job `sqlscript_parser_scenario` with its generated methods:

```mermaid
flowchart TB
    subgraph M1["tSQLScriptParser_1Process()"]
        direction TB
        a["begin tSQLScriptParser_1<br/>for each statement {"] --> b["begin / main / end tJava_1"]
        b --> c{"RunIf conditions"}
        c --> e["end tSQLScriptParser_1<br/>} // close for loop"]
    end
    subgraph M2["tPostgresqlRow_1Process()"]
        r["begin / main / end tPostgresqlRow_1"]
    end
    subgraph M3["tPostgresqlInput_1Process()"]
        i["begin tLogRow_1 → begin tPostgresqlInput_1 (loop)<br/>main … main<br/>end tPostgresqlInput_1 → end tLogRow_1"]
    end
    c -->|"type != query"| M2
    c -->|"type == query"| M3
```

Three subjobs, three methods. The iteration lives inside the first method; the RunIf links are method calls from inside that loop.

---

Previous: [4. The code parts](04-code-parts.md) · Next: [6. From JET template to job code](06-template-to-job-code.md)
