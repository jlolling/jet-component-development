# 5. Konnektoren und wo sie im Job wirken

## 5.1 Überblick

Ein Konnektor ist eine Art von Verbindung, die eine Komponente annimmt oder anbietet. Der Deskriptor deklariert sie unter `CONNECTORS` (siehe [3.2](03-component-structure.md#connectors)); Studio lässt den Anwender nur Verbindungen ziehen, die dort deklariert sind, und nur so viele, wie die Grenzen erlauben.

Es gibt zwei Familien:

- **Row-Konnektoren** transportieren Daten, Zeile für Zeile: `FLOW` (Main, Reject, Filter …), `LOOKUP`, `MERGE`. Komponenten, die so verbunden sind, gehören zum **selben Subjob**, und ihr Code wird ineinander verschachtelt (siehe [4.6](04-code-parts.md#46-die-verschachtelung-eines-flows)).
- **Trigger-Konnektoren** transportieren keine Daten. Sie entscheiden, **wann** ein anderer Teil des Jobs läuft: `ITERATE`, `SUBJOB_OK`, `SUBJOB_ERROR`, `COMPONENT_OK`, `COMPONENT_ERROR`, `RUN_IF`.

Ein wichtiger Punkt für Komponentenentwickler: **Den Code für Trigger-Verbindungen schreiben nicht Ihre Templates.** Die Framework-Templates von Studio erzeugen ihn um Ihren Code herum. Ihre Komponente muss nur deklarieren, welche Trigger sie erlaubt. Dieses Kapitel erklärt, wo Studio diesen Code einfügt, denn das bestimmt, wann Ihre begin-, main-, end- und finally-Teile laufen.

### Konnektortypen

| `CTYPE` im Deskriptor | Name in Studio | `EConnectionType` in der API | Familie |
|---|---|---|---|
| `FLOW` | Main / Row | `FLOW_MAIN` | Row |
| `FLOW` mit `NAME="REJECT"`, `NAME="FILTER"` … | Reject, Filter … | `FLOW_MAIN` (Konnektorname `REJECT` …) | Row |
| `LOOKUP` | Lookup | `FLOW_REF` | Row |
| `MERGE` | Merge | `FLOW_MERGE` | Row |
| `TABLE`, `TABLE_REF` | ELT-Verbindungen | `TABLE`, `TABLE_REF` | nur ELT |
| `ITERATE` | Iterate | `ITERATE` | Trigger |
| `SUBJOB_OK` | OnSubjobOk | `ON_SUBJOB_OK` | Trigger |
| `SUBJOB_ERROR` | OnSubjobError | `ON_SUBJOB_ERROR` | Trigger |
| `COMPONENT_OK` | OnComponentOk | `ON_COMPONENT_OK` | Trigger |
| `COMPONENT_ERROR` | OnComponentError | `ON_COMPONENT_ERROR` | Trigger |
| `RUN_IF` | Run if | `RUN_IF` | Trigger |
| `ROWS_END` | (intern, für virtuelle Komponenten) | `ON_ROWS_END` | Trigger |

### Grenzen

```xml
<CONNECTOR CTYPE="FLOW" MIN_INPUT="1" MAX_INPUT="1" MIN_OUTPUT="0" MAX_OUTPUT="1"/>
```

| Attribut | Bedeutung |
|---|---|
| `MIN_INPUT`, `MAX_INPUT` | Wie viele Verbindungen dieses Typs an der Komponente enden dürfen |
| `MIN_OUTPUT`, `MAX_OUTPUT` | Wie viele an der Komponente beginnen dürfen |
| kein Attribut | Keine Begrenzung |
| `0` | In dieser Richtung nicht erlaubt |

Bei Triggern zählt auch die Eingangsseite. `SUBJOB_OK` mit `MAX_INPUT="1"` bedeutet, dass die Komponente Ziel eines OnSubjobOk sein kann, also einen Subjob starten kann. Eine Komponente, die keinen Subjob starten kann (`STARTABLE="false"`), nimmt die Verbindung ohnehin nicht an.

Die meisten Komponenten deklarieren den vollständigen Satz an Triggern, so wie `tReplaceNull`:

```xml
<CONNECTOR CTYPE="FLOW" MAX_INPUT="1" MAX_OUTPUT="1"/>
<CONNECTOR CTYPE="ITERATE" MAX_OUTPUT="0" MAX_INPUT="0"/>
<CONNECTOR CTYPE="SUBJOB_OK" MAX_INPUT="1"/>
<CONNECTOR CTYPE="SUBJOB_ERROR" MAX_INPUT="1"/>
<CONNECTOR CTYPE="COMPONENT_OK"/>
<CONNECTOR CTYPE="COMPONENT_ERROR"/>
<CONNECTOR CTYPE="RUN_IF"/>
```

`ITERATE` ist hier in beiden Richtungen verboten: Eine Komponente mitten in einem Flow kann weder eine Iteration steuern noch iteriert werden.

## 5.2 Row-Konnektoren

### FLOW: die Haupt-Row-Verbindung

Der Haupt-Flow ist der normale Eingang und Ausgang einer Komponente. Im generierten Code ist jede Row-Verbindung eine Variable mit dem Namen der Verbindung (`row1`, `row2` …) vom Typ einer generierten Klasse `<name>Struct` mit einem öffentlichen Feld pro Schemaspalte.

Ein Template findet die Namen über den Knoten:

```java
// eingehender Haupt-Flow
List<? extends IConnection> inConns = node.getIncomingConnections();
String incomingConnName = inConns.get(0).getName();            // "row3"

// ausgehende Datenverbindungen, sortiert wie in Studio angezeigt
for (IConnection conn : node.getOutgoingSortedConnections()) {
    if (conn.getLineStyle().hasConnectionCategory(IConnectionCategory.DATA)) {
        String outgoingConnName = conn.getName();                 // "row2"
    }
}
```

Prüfen Sie auf `IConnectionCategory.DATA`: Die Liste der ausgehenden Verbindungen enthält auch Trigger.

### Benannte Row-Konnektoren: REJECT, FILTER und andere

Eine Komponente kann mehr als einen Row-Ausgang anbieten. Jeder zusätzliche Ausgang ist ein `FLOW`-Konnektor mit eigenem `NAME`:

```xml
<!-- tJSONDocInputStream -->
<CONNECTOR CTYPE="FLOW" MIN_INPUT="0" MAX_INPUT="0" MIN_OUTPUT="0" MAX_OUTPUT="1"/>
<CONNECTOR NAME="REJECT" CTYPE="FLOW" MAX_INPUT="0" MAX_OUTPUT="1" LINE_STYLE="2" COLOR="FF0000"/>
```

```xml
<!-- tFilterRow aus Studio -->
<CONNECTOR CTYPE="FLOW" MAX_OUTPUT="0" MAX_INPUT="1" />
<CONNECTOR NAME="FILTER" CTYPE="FLOW" MAX_OUTPUT="1" COLOR="086438" BASE_SCHEMA="FLOW" />
<CONNECTOR NAME="REJECT" CTYPE="FLOW" MAX_OUTPUT="1" LINE_STYLE="2" COLOR="f36300" BASE_SCHEMA="FLOW" />
```

| Attribut | Bedeutung |
|---|---|
| `NAME` | Name des Ausgangs, angezeigt im Kontextmenü, wenn der Anwender eine Verbindung zieht |
| `LINE_STYLE`, `COLOR` | Wie die Verbindung gezeichnet wird (`2` = gestrichelt) |
| `BASE_SCHEMA` | Der Ausgang übernimmt sein Schema vom hier genannten Konnektor |

Das Template unterscheidet die Ausgänge am Konnektornamen:

```java
for (IConnection conn : node.getOutgoingSortedConnections()) {
    if ("REJECT".equals(conn.getConnectorName())) {
        rejectConnName = conn.getName();
    } else if (conn.getLineStyle().hasConnectionCategory(IConnectionCategory.DATA)) {
        mainConnName = conn.getName();
    }
}
```

Eine Komponente mit mehreren Ausgängen füllt pro Zeile nur einige davon. Sie setzt die anderen auf `null` und deklariert `HAS_CONDITIONAL_OUTPUTS="true"`, damit Studio jeden Zweig in `if (rowX != null)` einschließt (siehe [4.6](04-code-parts.md#bedingte-ausgänge)).

### LOOKUP und MERGE

- `LOOKUP` (`FLOW_REF`) ist ein zweiter Eingang, der vollständig gelesen wird, **bevor** der Haupt-Flow startet, zum Beispiel die Lookup-Tabellen von `tMap`. Studio generiert den Lookup-Flow als eigenen Subjob, der zuerst läuft. Eigene Komponenten brauchen das selten.
- `MERGE` (`FLOW_MERGE`) führt mehrere Flows zu einem Ausgang zusammen, wie bei `tUnite`.

### Schemas

Das Schema der Komponente (Parameter vom Typ `SCHEMA_TYPE`) wird über den Knoten gelesen:

```java
List<IMetadataTable> metadatas = node.getMetadataList();
IMetadataTable metadata = metadatas.get(0);
for (IMetadataColumn column : metadata.getListColumns()) {
    String name = column.getLabel();             // Feldname in rowXStruct
    String talendType = column.getTalendType();  // z. B. "id_String"
    boolean nullable = column.isNullable();
    boolean key = column.isKey();
    String pattern = column.getPattern();        // Datumsmuster, z. B. "\"dd-MM-yyyy\""
}
```

Das Schema einer Verbindung ist als `connection.getMetadataTable()` verfügbar. Bei einer Komponente mit einem Schema sind beide gleich; bei Komponenten mit mehreren Ausgängen trägt jede Verbindung das Schema ihres Konnektors.

## 5.3 ITERATE

`ITERATE` führt die verbundenen Komponenten **einmal pro Iteration** aus. Die iterierende Komponente öffnet in ihrem begin-Teil eine Schleife und schließt sie in ihrem end-Teil; Studio generiert den vollständigen Code der iterierten Komponenten **innerhalb** dieser Schleife, in **derselben Subjob-Methode**.

Der Job `sqlscript_parser_scenario`:

```mermaid
flowchart LR
    P[tSQLScriptParser_1] -->|Iterate| J["tJava_1"]
    J -->|"If: type != query"| R[tPostgresqlRow_1]
    J -->|"If: type == query"| I[tPostgresqlInput_1] -->|row1| L[tLogRow_1]
```

Der generierte Code, gekürzt:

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

Zu beachten:

- `tJava_1` durchläuft seine begin-, main- **und** end-Teile in jeder Iteration. Eine Komponente, die iteriert wird, muss damit rechnen: Alles, was sie in begin öffnet, sollte sie in end schließen.
- Die iterierten Komponenten sehen die Werte der aktuellen Iteration über die `globalMap`. Deshalb veröffentlicht eine iterierende Komponente ihre Werte als `RETURNS` mit `AVAILABILITY="FLOW"` und schreibt sie zu Beginn jedes Schleifendurchlaufs, wie `tSQLScriptParser` es tut.
- Die Schleife wird vom end-Teil der iterierenden Komponente geschlossen. Deren eigener end-Code nach der schließenden Klammer läuft einmal, nach der letzten Iteration.

### ITERATE deklarieren

```xml
<!-- tSQLScriptParser: steuert Iterationen, kann auch selbst iteriert werden -->
<CONNECTOR CTYPE="ITERATE" MAX_INPUT="1"/>
```

| Deklaration | Bedeutung |
|---|---|
| `MAX_OUTPUT="0"` | Die Komponente kann keine Iteration steuern |
| `MAX_INPUT="0"` | Die Komponente kann nicht iteriert werden |
| keine Grenze am Ausgang | Die Komponente kann Iterationen steuern |

Nur Komponenten, die tatsächlich in begin eine Schleife öffnen und sie in end schließen, sollten ein ausgehendes `ITERATE` erlauben.

### Parallele Iteration

Der Anwender kann an einer Iterate-Verbindung *parallele Ausführung* einschalten. Studio führt dann jede Iteration in einem Thread-Pool aus. Im Job `test_tPostgresqlTableTransfer_parallel` erhält der begin-Teil von `tLoop_1` diesen zusätzlichen Code von Studio:

```java
TalendThreadPool mtp_tPostgresqlConnection_2 = new TalendThreadPool(8);
```

und sein end-Teil wartet auf alle Threads, bevor es weitergeht:

```java
mtp_tPostgresqlConnection_2.waitForEndOfQueue();
```

Für Komponentenentwickler heißt das: Eine Komponente, die parallel iteriert werden kann, darf keinen Zustand zwischen Instanzen über statische Felder oder feste `globalMap`-Schlüssel ohne `cid` teilen. Mehrere Iterationen führen denselben generierten Code gleichzeitig aus.

## 5.4 Subjob-Trigger: OnSubjobOk und OnSubjobError

Jeder Subjob wird zu einer eigenen Methode, benannt nach seiner ersten Komponente: `tJSONDocOpen_1Process(globalMap)`. Subjob-Trigger verbinden diese Methoden.

### OnSubjobOk

Der Job `test_tJSONDocOutput_null_empty` hat drei Subjobs in einer Kette:

```mermaid
flowchart TB
    O[tJSONDocOpen_1] -->|OnSubjobOk| F[tFixedFlowInput_1]
    F -->|row1| W[tJSONDocOutput_1]
    F -->|OnSubjobOk| S[tJSONDocSave_1]
```

Die generierte Methode des zweiten Subjobs, gekürzt:

```java
public void tFixedFlowInput_1Process(final java.util.Map<String, Object> globalMap) throws TalendException {
    globalMap.put("tFixedFlowInput_1_SUBPROCESS_STATE", 0);
    String currentComponent = "";
    java.util.Map<String, Object> resourceMap = new java.util.HashMap<String, Object>();
    try {
        ...
        /** [tJSONDocOutput_1 begin ] start */  ...
        /** [tFixedFlowInput_1 begin ] start */ ...    // öffnet die Schleife
            /** [tFixedFlowInput_1 main ] start */ ...
            /** [tJSONDocOutput_1 main ] start */ ...
        /** [tFixedFlowInput_1 end ] start */ ...      // schließt die Schleife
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

Der Aufruf des nächsten Subjobs ist die **letzte Anweisung im `try`-Block**, nach allen end-Teilen. Daraus folgt zweierlei:

1. Der nächste Subjob läuft nur, wenn der aktuelle keine Exception geworfen hat.
2. Der nächste Subjob läuft **vor** den finally-Teilen des aktuellen. In einer Kette von Subjobs verschachteln sich die Methodenaufrufe: Während `tJSONDocSave_1` läuft, liegen die Methoden beider vorheriger Subjobs noch auf dem Aufrufstapel, und ihre finally-Teile laufen erst danach, in umgekehrter Reihenfolge. Ressourcen, die nur in einem finally-Teil geschlossen werden, bleiben offen, bis die ganze Kette fertig ist. Schließen Sie Ressourcen im end-Teil, wenn alles gut gegangen ist, und verwenden Sie finally nur als Sicherheitsnetz.

### OnSubjobError

Scheitert ein Subjob, wandert seine Exception bis zu der Methode, die die Kette gestartet hat, der Hauptmethode des Jobs (`runJobInTOS`). Dort wird sie gefangen, und die Fehlerbehandlung von Studio ruft eine für die gescheiterte Komponente generierte Methode `<cid>_error(...)` auf, die wiederum `<Subjob-Start>_onSubJobError(...)` aufruft. Diese letzte Methode ruft das Ziel der OnSubjobError-Verbindung auf:

```java
public void tJSONDocOpen_1_onSubJobError(Exception exception, String errorComponent,
        final java.util.Map<String, Object> globalMap) throws TalendException {
    ...
    // ein Aufruf pro OnSubjobError-Verbindung dieses Subjobs
    <target>Process(globalMap);
}
```

Das Ziel von OnSubjobError läuft also **nachdem** der gescheiterte Subjob verlassen wurde, einschließlich seiner finally-Teile. Ohne OnSubjobError- (oder OnComponentError-)Verbindung endet der Job mit dem Status failure.

## 5.5 Komponenten-Trigger: OnComponentOk und OnComponentError

### OnComponentOk

OnComponentOk startet einen neuen Subjob **direkt nach dem end-Teil einer Komponente**, nicht nach dem ganzen Subjob. Studio generiert den Aufruf unmittelbar hinter dem end-Teil der Komponente.

Im Job `test_tPostgresqlTableTransfer_parallel`:

```mermaid
flowchart LR
    L[tLoop_1] -->|Iterate| C2["tPostgresqlConnection_2<br/>(source)"]
    C2 -->|OnComponentOk| C3["tPostgresqlConnection_3<br/>(target)"]
    C3 -->|OnSubjobOk| T[tPostgresqlTableTransfer_1]
```

wird der end-Teil von `tPostgresqlConnection_2` zu:

```java
/** [tPostgresqlConnection_2 end ] start */
currentComponent="tPostgresqlConnection_2";
ok_Hash.put("tPostgresqlConnection_2", true);
end_Hash.put("tPostgresqlConnection_2", System.currentTimeMillis());

tPostgresqlConnection_3Process(globalMap);     // <-- OnComponentOk
/** [tPostgresqlConnection_2 end ] stop */
```

Weil `tPostgresqlConnection_2` von `tLoop_1` iteriert wird, erfolgt dieser Aufruf **in jeder Iteration**, und mit ihm der Subjob `tPostgresqlConnection_3` und sein OnSubjobOk-Nachfolger `tPostgresqlTableTransfer_1`.

Im Vergleich zu OnSubjobOk:

| | OnSubjobOk | OnComponentOk |
|---|---|---|
| Geht aus von | der ersten Komponente eines Subjobs | einer beliebigen Komponente |
| Wann | nach allen end-Teilen des Subjobs | direkt nach dem end-Teil dieser Komponente |
| Innerhalb einer Iteration | einmal aufgerufen, nach dem Subjob (einschließlich aller Iterationen) | einmal pro Iteration aufgerufen, wenn die Komponente iteriert wird |
| Andere Komponenten des aktuellen Subjobs | haben alle ihre end-Teile beendet | Komponenten nach dieser haben ihre end-Teile noch nicht ausgeführt |

### OnComponentError

Tritt eine Exception auf, während eine Komponente mit OnComponentError-Verbindung läuft, ruft die Fehlerbehandlung von Studio (derselbe Weg wie bei OnSubjobError) den Ziel-Subjob auf statt der Subjob-Fehlerbehandlung:

```java
public void tMyComponent_1_error(Exception exception, String errorComponent,
        final java.util.Map<String, Object> globalMap) throws TalendException {
    ...
    errorCode = null;
    <target>Process(globalMap);                 // Ziel von OnComponentError
    if (!"failure".equals(status)) {
        status = "end";
    }
    ...
}
```

Der Status wird zurückgesetzt: Ein behandelter Fehler lässt den Job nicht scheitern. Das ist der Grund, warum `currentComponent = "<cid>";` am Anfang jedes Teils wichtig ist: Es entscheidet, welche Fehlerbehandlung welcher Komponente läuft.

## 5.6 RunIf

Eine RunIf-Verbindung trägt eine Java-Bedingung, die der Anwender schreibt. Studio wertet sie **nach dem end-Teil** der Quellkomponente aus, an derselben Stelle wie OnComponentOk. Aus `sqlscript_parser_scenario`:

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

Da `tJava_1` iteriert wird, werden beide Bedingungen in jeder Iteration ausgewertet.

Für Komponentenentwickler ist RunIf der Grund, warum Rückgabewerte **vor oder im end-Teil** geschrieben werden müssen: Eine Bedingung wie `((Integer)globalMap.get("tMyComponent_1_NB_LINE")) > 0` wird direkt nach dem end-Teil ausgewertet. Ein im finally-Teil geschriebener Wert käme zu spät.

## 5.7 Zusammenfassung

| Konnektor | Code erzeugt von | Position im generierten Code | Läuft |
|---|---|---|---|
| `FLOW` | Ihren Templates (main-Teile) + Studio (Row-Structs, Zweige) | Verschachtelt in der Schleife der Input-Komponente | Einmal pro Zeile |
| `ITERATE` | Ihrem begin/end (Schleife) + Studio | Die iterierten Komponenten innerhalb der Schleife der iterierenden, dieselbe Methode | Einmal pro Iteration |
| `SUBJOB_OK` | Studio | Letzte Anweisung im `try` der Subjob-Methode, vor den finally-Teilen | Nachdem der Subjob erfolgreich war |
| `SUBJOB_ERROR` | Studio | `<Start>_onSubJobError()`, aufgerufen von der Fehlerbehandlung des Jobs | Nachdem der Subjob gescheitert ist und verlassen wurde |
| `COMPONENT_OK` | Studio | Direkt nach dem end-Teil der Komponente | Nachdem die Komponente fertig ist, einmal pro Iteration, falls iteriert |
| `COMPONENT_ERROR` | Studio | `<cid>_error()`, aufgerufen von der Fehlerbehandlung des Jobs | Nachdem die Komponente gescheitert ist |
| `RUN_IF` | Studio | Direkt nach dem end-Teil der Komponente, in `if (Bedingung)` | Nachdem die Komponente fertig ist, wenn die Bedingung wahr ist |

Was das für das Schreiben von Komponenten bedeutet:

- Schreiben Sie Rückgabewerte in begin (Verfügbarkeit `FLOW`) oder end (Verfügbarkeit `AFTER`), nie nur in finally.
- Schließen Sie Ressourcen bei Erfolg in end. Verwenden Sie finally als Sicherheitsnetz für Fehler.
- Rechnen Sie damit, dass eine Komponente in einem Joblauf mehrmals laufen kann (Iteration, OnComponentOk innerhalb einer Schleife), möglicherweise parallel.
- Setzen Sie die Konnektorgrenzen so, dass Studio Konfigurationen verhindert, die Ihre Templates nicht beherrschen.

## 5.8 Das Gesamtbild eines Jobs

Der Job `sqlscript_parser_scenario` mit seinen generierten Methoden:

```mermaid
flowchart TB
    subgraph M1["tSQLScriptParser_1Process()"]
        direction TB
        a["begin tSQLScriptParser_1<br/>for each statement {"] --> b["begin / main / end tJava_1"]
        b --> c{"RunIf-Bedingungen"}
        c --> e["end tSQLScriptParser_1<br/>} // close for loop"]
    end
    subgraph M2["tPostgresqlRow_1Process()"]
        r["begin / main / end tPostgresqlRow_1"]
    end
    subgraph M3["tPostgresqlInput_1Process()"]
        i["begin tLogRow_1 → begin tPostgresqlInput_1 (Schleife)<br/>main … main<br/>end tPostgresqlInput_1 → end tLogRow_1"]
    end
    c -->|"type != query"| M2
    c -->|"type == query"| M3
```

Drei Subjobs, drei Methoden. Die Iteration liegt in der ersten Methode; die RunIf-Verbindungen sind Methodenaufrufe aus dieser Schleife heraus.

---

Zurück: [4. Die Code-Teile](04-code-parts.md) · Weiter: [6. Vom JET-Template zum Job-Code](06-template-to-job-code.md)
