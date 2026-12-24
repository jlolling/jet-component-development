# Anhang B: Referenz der Code-Generierungs-API

Die Klassen und Methoden, die Komponenten-Templates am häufigsten verwenden. Alle laufen **zur Generierungszeit**, in Studio. Paketnamen werden einmal pro Klasse angegeben.

## Einstiegspunkt

```java
CodeGeneratorArgument codeGenArgument = (CodeGeneratorArgument) argument;
INode node = (INode) codeGenArgument.getArgument();
String cid = node.getUniqueName();
```

### `org.talend.designer.codegen.config.CodeGeneratorArgument`

| Methode | Liefert |
|---|---|
| `getArgument()` | Den Knoten (`INode`) bei Komponenten-Templates |
| `getCodePart()` | Den Teil, der gerade generiert wird (`ECodePart.BEGIN`, `MAIN`, `END`, `FINALLY` …) |
| `isStatistics()`, `isTrace()` | Ob Statistik oder Tracing für den Lauf eingeschaltet sind |

## Knoten

### `org.talend.core.model.process.INode`

| Methode | Liefert |
|---|---|
| `getUniqueName()` | Die `cid`, z. B. `tReplaceNull_1` |
| `getComponent().getName()` | Den Komponentennamen, z. B. `tReplaceNull` |
| `getProcess()` | Den Job (`IProcess`) |
| `getMetadataList()` | Die Schemas (`List<IMetadataTable>`) |
| `getIncomingConnections()` | Alle eingehenden Verbindungen |
| `getIncomingConnections(EConnectionType type)` | Eingehende Verbindungen eines Typs |
| `getOutgoingConnections()` | Alle ausgehenden Verbindungen |
| `getOutgoingConnections(EConnectionType type)` | Ausgehende Verbindungen eines Typs |
| `getOutgoingSortedConnections()` | Ausgehende Verbindungen in der Reihenfolge, die Studio anzeigt |
| `isActivate()` | Ob die Komponente aktiv ist |

## Parameter

### `org.talend.core.model.process.ElementParameterParser`

| Methode | Liefert |
|---|---|
| `getValue(node, "__NAME__")` | Den Wert eines Parameters als `String` |
| `getObjectValue(node, "__NAME__")` | Den Wert als Objekt; bei `TABLE` eine `List<Map<String, String>>` |
| `getValue(node.getProcess(), "__NAME__")` | Eine Job-Einstellung, z. B. `__LOG4J_ACTIVATE__` |

Werte je Feldtyp: siehe [Anhang A](appendix-a-descriptor-reference.md#feldtypen).

## Verbindungen

### `org.talend.core.model.process.IConnection`

| Methode | Liefert |
|---|---|
| `getName()` | Name der Verbindung, z. B. `row1`; zugleich der Name der Row-Variablen im Job |
| `getUniqueName()` | Eindeutiger Name der Verbindung |
| `getConnectorName()` | Name des Konnektors, z. B. `FLOW`, `REJECT` |
| `getLineStyle()` | Den Typ als `EConnectionType` |
| `getLineStyle().hasConnectionCategory(IConnectionCategory.DATA)` | `true` für Row-Verbindungen |
| `getMetadataTable()` | Schema der Verbindung |
| `getSource()`, `getTarget()` | Die Knoten an beiden Enden |
| `getCondition()` | Die Bedingung einer RunIf-Verbindung |

### `org.talend.core.model.process.EConnectionType`

`FLOW_MAIN`, `FLOW_REF`, `FLOW_MERGE`, `ITERATE`, `ON_SUBJOB_OK`, `ON_SUBJOB_ERROR`, `ON_COMPONENT_OK`, `ON_COMPONENT_ERROR`, `RUN_IF`, `ON_ROWS_END`, `TABLE`, `TABLE_REF`, `REJECT` und einige für Routen und parallele Ausführung.

### `org.talend.core.model.process.IConnectionCategory`

Kategorien für `hasConnectionCategory(...)`: `DATA`, `MAIN`, `FLOW`, `EXECUTION`, `CONDITION`, `DEPENDENCY` und andere. `DATA` ist die, die Templates am häufigsten brauchen.

## Schemas

### `org.talend.core.model.metadata.IMetadataTable`

| Methode | Liefert |
|---|---|
| `getListColumns()` | Die Spalten (`List<IMetadataColumn>`) |
| `getTableName()` | Name des Schemas |

### `org.talend.core.model.metadata.IMetadataColumn`

| Methode | Liefert |
|---|---|
| `getLabel()` | Spaltenname, zugleich der Feldname in `rowXStruct` |
| `getTalendType()` | Talend-Typ, z. B. `id_String`, `id_Integer`, `id_Date` |
| `isNullable()` | Ob `null` erlaubt ist |
| `isKey()` | Schlüsselspalte |
| `getLength()`, `getPrecision()` | Länge und Genauigkeit |
| `getPattern()` | Datumsmuster als Java-Ausdruck, z. B. `"dd-MM-yyyy"` mit Anführungszeichen |
| `getDefault()` | Vorgabewert aus dem Schema |
| `getComment()` | Kommentar |

### `org.talend.core.model.metadata.types.JavaTypesManager`

| Methode | Liefert |
|---|---|
| `getJavaTypeFromId(talendType)` | Den `JavaType` eines Talend-Typs |
| `getTypeToGenerate(talendType, nullable)` | Den zu deklarierenden Java-Typnamen, z. B. `Integer` oder `int` |
| `isJavaPrimitiveType(talendType, nullable)` | Ob der generierte Typ primitiv ist |

Nullable Spalten werden als Wrapper-Typen generiert (`Integer`), nicht nullable Spalten numerischer Typen als primitive Typen (`int`). Verwenden Sie `getTypeToGenerate`, statt Typnamen selbst zusammenzusetzen.

## Hilfsklassen

### `org.talend.core.model.utils.NodeUtil`

Hilfsmethoden zum Durchlaufen des Job-Graphen, die Studios eigene Templates verwenden, zum Beispiel `NodeUtil.getAllInLineJobConnections(node)`. Für einfache Fälle sind die Methoden von `INode` vorzuziehen.

## Im generierten Code (Laufzeit)

Diese Namen existieren in jeder generierten Subjob-Methode und können vom generierten Code verwendet werden:

| Name | Bedeutung |
|---|---|
| `globalMap` | `Map<String, Object>`, die der ganze Job gemeinsam nutzt |
| `resourceMap` | `Map<String, Object>` des aktuellen Subjobs, für Objekte, die der finally-Teil braucht |
| `currentComponent` | Name der laufenden Komponente, von Studio gesetzt |
| `context` | Die Kontextvariablen des Jobs |
| `row1`, `row2` … | Aktuelle Zeile jeder Row-Verbindung (`row1Struct` …) |

---

Zurück zum [Inhalt](README.md)
