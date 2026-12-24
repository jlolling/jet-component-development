<!-- translated from de/appendix-b-api-reference.md, revision 2026-12-24 -->

# Appendix B: Code generation API reference

The classes and methods that component templates use most. All of them run **at generation time**, inside Studio. Package names are given once per class.

## Entry point

```java
CodeGeneratorArgument codeGenArgument = (CodeGeneratorArgument) argument;
INode node = (INode) codeGenArgument.getArgument();
String cid = node.getUniqueName();
```

### `org.talend.designer.codegen.config.CodeGeneratorArgument`

| Method | Returns |
|---|---|
| `getArgument()` | The node (`INode`) for component templates |
| `getCodePart()` | The part being generated (`ECodePart.BEGIN`, `MAIN`, `END`, `FINALLY` …) |
| `isStatistics()`, `isTrace()` | Whether statistics or tracing are switched on for the run |

## Node

### `org.talend.core.model.process.INode`

| Method | Returns |
|---|---|
| `getUniqueName()` | The `cid`, e.g. `tReplaceNull_1` |
| `getComponent().getName()` | The component name, e.g. `tReplaceNull` |
| `getProcess()` | The job (`IProcess`) |
| `getMetadataList()` | The schemas (`List<IMetadataTable>`) |
| `getIncomingConnections()` | All incoming connections |
| `getIncomingConnections(EConnectionType type)` | Incoming connections of one type |
| `getOutgoingConnections()` | All outgoing connections |
| `getOutgoingConnections(EConnectionType type)` | Outgoing connections of one type |
| `getOutgoingSortedConnections()` | Outgoing connections in the order shown in Studio |
| `isActivate()` | Whether the component is active |

## Parameters

### `org.talend.core.model.process.ElementParameterParser`

| Method | Returns |
|---|---|
| `getValue(node, "__NAME__")` | The value of a parameter as `String` |
| `getObjectValue(node, "__NAME__")` | The value as object; for `TABLE` a `List<Map<String, String>>` |
| `getValue(node.getProcess(), "__NAME__")` | A job setting, e.g. `__LOG4J_ACTIVATE__` |

Values by field type: see [Appendix A](appendix-a-descriptor-reference.md#field-types).

## Connections

### `org.talend.core.model.process.IConnection`

| Method | Returns |
|---|---|
| `getName()` | Name of the connection, e.g. `row1`; also the name of the row variable in the job |
| `getUniqueName()` | Unique name of the connection |
| `getConnectorName()` | Name of the connector, e.g. `FLOW`, `REJECT` |
| `getLineStyle()` | The type as `EConnectionType` |
| `getLineStyle().hasConnectionCategory(IConnectionCategory.DATA)` | `true` for row connections |
| `getMetadataTable()` | Schema of the connection |
| `getSource()`, `getTarget()` | The nodes at both ends |
| `getCondition()` | The condition of a RunIf connection |

### `org.talend.core.model.process.EConnectionType`

`FLOW_MAIN`, `FLOW_REF`, `FLOW_MERGE`, `ITERATE`, `ON_SUBJOB_OK`, `ON_SUBJOB_ERROR`, `ON_COMPONENT_OK`, `ON_COMPONENT_ERROR`, `RUN_IF`, `ON_ROWS_END`, `TABLE`, `TABLE_REF`, `REJECT`, and some for routes and parallel execution.

### `org.talend.core.model.process.IConnectionCategory`

Categories for `hasConnectionCategory(...)`: `DATA`, `MAIN`, `FLOW`, `EXECUTION`, `CONDITION`, `DEPENDENCY` and others. `DATA` is the one templates need most.

## Schemas

### `org.talend.core.model.metadata.IMetadataTable`

| Method | Returns |
|---|---|
| `getListColumns()` | The columns (`List<IMetadataColumn>`) |
| `getTableName()` | Name of the schema |

### `org.talend.core.model.metadata.IMetadataColumn`

| Method | Returns |
|---|---|
| `getLabel()` | Column name, also the field name in `rowXStruct` |
| `getTalendType()` | Talend type, e.g. `id_String`, `id_Integer`, `id_Date` |
| `isNullable()` | Whether `null` is allowed |
| `isKey()` | Key column |
| `getLength()`, `getPrecision()` | Length and precision |
| `getPattern()` | Date pattern as Java expression, e.g. `"dd-MM-yyyy"` with quotes |
| `getDefault()` | Default value from the schema |
| `getComment()` | Comment |

### `org.talend.core.model.metadata.types.JavaTypesManager`

| Method | Returns |
|---|---|
| `getJavaTypeFromId(talendType)` | The `JavaType` of a Talend type |
| `getTypeToGenerate(talendType, nullable)` | The Java type name to declare, e.g. `Integer` or `int` |
| `isJavaPrimitiveType(talendType, nullable)` | Whether the generated type is primitive |

Nullable columns are generated as wrapper types (`Integer`), non-nullable columns of number types as primitives (`int`). Use `getTypeToGenerate` instead of building type names yourself.

## Utilities

### `org.talend.core.model.utils.NodeUtil`

Helpers for walking the job graph, used by Studio's own templates, for example `NodeUtil.getAllInLineJobConnections(node)`. Prefer the `INode` methods for simple cases.

## In the generated code (runtime)

These names exist in every generated subjob method and can be used by the generated code:

| Name | Meaning |
|---|---|
| `globalMap` | `Map<String, Object>` shared by the whole job |
| `resourceMap` | `Map<String, Object>` of the current subjob, for objects the finally part needs |
| `currentComponent` | Name of the running component, set by Studio |
| `context` | The context variables of the job |
| `row1`, `row2` … | Current row of each row connection (`row1Struct` …) |

---

Back to [contents](README.md)
