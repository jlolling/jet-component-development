# 4. Die Code-Teile: begin, main, end, finally

## 4.1 Warum der Code in Teile zerlegt wird

In einem Datenfluss wandern die Zeilen **einzeln** von einer Komponente zur nächsten. Ein Job wie `test_tReplaceNull`

```mermaid
flowchart LR
    A[tFixedFlowInput_1] -->|row1| B[tSchemaComplianceCheck_1] -->|row3| C[tReplaceNull_1] -->|row2| D[tLogRow_1]
```

führt nicht erst `tFixedFlowInput_1` vollständig aus, dann `tSchemaComplianceCheck_1` vollständig und so weiter. Studio generiert **eine Schleife** für den ganzen Flow. Innerhalb der Schleife durchläuft jede Zeile alle vier Komponenten, bevor die nächste Zeile gelesen wird.

Damit das funktioniert, muss jede Komponente ihren Code in Stücke zerlegen, die Studio an verschiedenen Stellen um diese Schleife herum und in ihr platzieren kann:

| Teil | Datei | Läuft | Typischer Inhalt |
|---|---|---|---|
| begin | `_begin.javajet` | einmal, vor der ersten Zeile | Variablen deklarieren, Hilfsobjekte erzeugen, Ressourcen öffnen. Eine Input-Komponente **öffnet hier die Schleife**. |
| main | `_main.javajet` | einmal pro Zeile | Die aktuelle Zeile verarbeiten: Eingangszeile lesen, Ausgangszeile füllen |
| end | `_end.javajet` | einmal, nach der letzten Zeile | Eine Input-Komponente **schließt hier die Schleife**. Statistiken schreiben, Rückgabewerte setzen, Ressourcen bei Erfolg schließen. |
| finally | `_finally.javajet` | einmal, am Ende des Subjobs, auch nach einem Fehler | Ressourcen freigeben, die keinesfalls offen bleiben dürfen |

Der Code-Generator von Talend kennt weitere Teile (`process_data_begin`, `process_data_end` und einige interne), die aber von Studios eigenen Framework-Templates geschrieben werden. Eine eigene Komponente arbeitet mit diesen vier.

## 4.2 Der begin-Teil

Der begin-Teil läuft einmal, bevor die erste Zeile ankommt. In `tReplaceNull_begin.javajet` liest der **Generator** das Schema und die Einstellungen, und der **generierte Code** deklariert eine Hilfsklasse, die eine Zeile kopiert und dabei `null`-Werte ersetzt:

```jsp
<%
    CodeGeneratorArgument codeGenArgument = (CodeGeneratorArgument) argument;
    INode node = (INode)codeGenArgument.getArgument();
    String cid = node.getUniqueName();
    ...
    boolean excludeKeyColumns = "true".equals(ElementParameterParser.getValue(node,"__IGNORE_NULL_VALUE_IN_KEYS__"));
    List<Map<String, String>> substitutions = (List<Map<String,String>>) ElementParameterParser.getObjectValue(node,"__SUBSTITUTIONS__");
    if (incomingConnName != null && outgoingConnName != null) { %>
    // helper to transfer values with null check
    final class Helper_<%=cid%> {
        ...
        public void fill(<%=incomingConnName%>Struct input_row, <%=outgoingConnName%>Struct output_row) throws Exception {
<%  for (int columnIndex = 0; columnIndex < listColumns.size(); columnIndex++) {
        ... eine Zeile pro Spalte ...
    } %>
        } // end of fill
    } // end of class
    final Helper_<%=cid%> helper_<%=cid%> = new Helper_<%=cid%>();
<% } %>
    int nb_line_<%=cid%> = 0;
```

Im Job `test_tReplaceNull` ist die eingehende Verbindung `row3` und die ausgehende `row2`. Der Code-Generator hat erzeugt:

```java
// helper to transfer values with null check
final class Helper_tReplaceNull_1 {
    public Object coalesce(Object value, Object columnDefaultValue, Object schemaDefaultValue, Object typeDefaultValue) { ... }

    /** fills the output flow with the input flow */
    public void fill(row3Struct input_row, row2Struct output_row) throws Exception {
        output_row.boolean_value = (Boolean) coalesce(input_row.boolean_value, null, null, false);
        output_row.string_value = (String) coalesce(input_row.string_value, "--", null, "X");
        ...
        output_row.int_value = input_row.int_value;
        output_row.key_col = input_row.key_col;
        // Document cannot be checked
        output_row.doc_value = input_row.doc_value;
        output_row.object_value = coalesce(input_row.object_value, null, null, new Object());
    } // end of fill
} // end of class
final Helper_tReplaceNull_1 helper_tReplaceNull_1 = new Helper_tReplaceNull_1();
int nb_line_tReplaceNull_1 = 0;
```

Beachten Sie, wie aus den Einstellungen fester Code geworden ist:

- Für `string_value` ist in der Tabelle der Komponente der Ersatzwert `"--"` eingetragen, deshalb steht `"--"` im Aufruf.
- `int_value` ist nicht nullable, und `key_col` ist eine Schlüsselspalte (und *Ignore null value in key columns* ist aktiviert), deshalb hat der Generator eine einfache Kopie ohne `coalesce` geschrieben.
- Die Zeilenklassen `row3Struct` und `row2Struct` erzeugt Studio aus den Schemas der Verbindungen; das Template verwendet nur ihre Namen.

Keine dieser Entscheidungen fällt zur Laufzeit. Der generierte Job enthält keine Spur der Einstellungen mehr, nur ihr Ergebnis.

## 4.3 Der main-Teil

Der main-Teil läuft einmal pro Zeile. Das Template von `tReplaceNull` ist kurz, weil die Arbeit im begin-Teil vorbereitet wurde:

```jsp
<%  if (incomingConnName != null && outgoingConnName != null) { %>
    nb_line_<%=cid%>++;
    helper_<%=cid%>.fill(<%=incomingConnName%>, <%=outgoingConnName%>);
<%  } %>
```

Generiert:

```java
nb_line_tReplaceNull_1++;
helper_tReplaceNull_1.fill(row3, row2);
```

`row3` und `row2` sind Variablen des Subjobs, die die aktuelle Zeile der jeweiligen Verbindung halten. Der main-Teil liest seine Eingangszeile aus der Variablen der eingehenden Verbindung und füllt die Variable der ausgehenden Verbindung; der main-Teil der nächsten Komponente liest dann diese Variable.

## 4.4 Der end-Teil

Der end-Teil läuft einmal nach der letzten Zeile. `tReplaceNull` veröffentlicht seinen Zeilenzähler:

```java
globalMap.put("tReplaceNull_1_NB_LINE",nb_line_tReplaceNull_1);
```

Typische Aufgaben im end-Teil:

- die Schleife schließen (Input-Komponenten, siehe [4.7](#47-rollen-von-komponenten-und-die-benötigten-teile)),
- Rückgabewerte (`RETURNS` mit `AVAILABILITY="AFTER"`) in die `globalMap` schreiben,
- erfolgreich geschriebene Ausgaben leeren (flush) und schließen,
- eine Zusammenfassung protokollieren.

## 4.5 Der finally-Teil

Der finally-Teil ist der einzige Teil, der auch **nach einem Fehler** läuft. Studio setzt alle finally-Teile eines Subjobs in den `finally`-Block der `try`-Anweisung des Subjobs (siehe [6.5](06-template-to-job-code.md#65-aufbau-der-generierten-job-klasse)).

`tJSONDocInputStream` nutzt ihn, um seine Eingabedatei auch dann zu schließen, wenn der Subjob scheitert:

```jsp
{
    // close the input file also if the subjob has failed
    de.jlo.talendcomp.json.streaming.JsonStreamParser <%=cid%> = (de.jlo.talendcomp.json.streaming.JsonStreamParser) globalMap.get("<%=cid%>");
    if (<%=cid%> != null) {
        try {
            <%=cid%>.close();
        } catch (Exception e) {
            // ignore, we are only cleaning up
        }
    }
}
```

Zwei Details sind wichtig:

1. **Der finally-Teil sieht die lokalen Variablen des begin-Teils nicht.** Die Teile begin, main und end laufen im `try`-Block, der finally-Teil im `finally`-Block, und das ist in Java ein anderer Gültigkeitsbereich. Das Objekt muss erneut gefunden werden, hier über die `globalMap` (der begin-Teil hat es dort abgelegt). Studio stellt außerdem in jeder Subjob-Methode eine Map namens `resourceMap` bereit, die genau für diesen Zweck gedacht ist und am Ende des Subjobs verworfen wird.
2. **Der finally-Teil darf keine Exception werfen.** Er läuft während der Fehlerbehandlung. Fangen Sie alles ab; eine Exception an dieser Stelle würde den ursprünglichen Fehler verdecken. (Studio umschließt die finally-Teile zwar zusätzlich mit einem eigenen `try`/`catch`, aber Ihr Code sollte sich nicht darauf verlassen.)

Der Code steht in `{ }`, damit seine Variablennamen nicht mit denen der finally-Teile anderer Komponenten kollidieren.

## 4.6 Die Verschachtelung eines Flows

Die Teile aller Komponenten eines Flows werden so platziert, dass sie **ineinander verschachtelt** sind. Das ist der Schlüssel zum Verständnis von generiertem Job-Code.

Für den Job `test_tReplaceNull` hat der Code-Generator diese Reihenfolge erzeugt (die Kommentare `[... begin ] start` markieren die Teile im generierten Code):

```java
// begin-Teile: von der letzten Komponente des Flows zurück zur ersten
[tLogRow_1 begin]                    // Tabellenausgabe vorbereiten
[tReplaceNull_1 begin]               // Helper_tReplaceNull_1, nb_line_... deklarieren
[tSchemaComplianceCheck_1 begin]     // eigene Hilfsklasse deklarieren
[tFixedFlowInput_1 begin]            // ... und die Schleife öffnen:
    for (...) {
        for (row1Struct tmpRow_tFixedFlowInput_1 : cacheList_tFixedFlowInput_1) {
            row1 = tmpRow_tFixedFlowInput_1;

            // main-Teile: in Flow-Reihenfolge, einmal pro Zeile
            [tFixedFlowInput_1 main]
            [tSchemaComplianceCheck_1 main]      // füllt row3 oder setzt es auf null
            if (row3 != null) {                  // vom Code-Generator eingefügt, siehe unten
                [tReplaceNull_1 main]            // helper_tReplaceNull_1.fill(row3, row2);
                [tLogRow_1 main]                 // row2 ausgeben
            }

// end-Teile: in Flow-Reihenfolge; der erste schließt die Schleife
[tFixedFlowInput_1 end]              //     }  }  schließt die Schleife
[tSchemaComplianceCheck_1 end]
[tReplaceNull_1 end]                 // globalMap.put("tReplaceNull_1_NB_LINE", ...)
[tLogRow_1 end]                      // Tabelle auf die Konsole schreiben

// finally-Teile (im finally-Block des Subjobs), in Flow-Reihenfolge
[tFixedFlowInput_1 finally]
[tSchemaComplianceCheck_1 finally]
[tReplaceNull_1 finally]
[tLogRow_1 finally]
```

Als Bild:

```mermaid
flowchart TB
    subgraph S["Subjob-Methode tFixedFlowInput_1Process()"]
        direction TB
        B4["begin tLogRow_1"] --> B3["begin tReplaceNull_1"] --> B2["begin tSchemaComplianceCheck_1"] --> B1["begin tFixedFlowInput_1<br/>öffnet die Schleife"]
        B1 --> L
        subgraph L["Schleife: einmal pro Zeile"]
            direction TB
            M1["main tFixedFlowInput_1"] --> M2["main tSchemaComplianceCheck_1"] --> M3["main tReplaceNull_1"] --> M4["main tLogRow_1"]
        end
        L --> E1["end tFixedFlowInput_1<br/>schließt die Schleife"] --> E2["end tSchemaComplianceCheck_1"] --> E3["end tReplaceNull_1"] --> E4["end tLogRow_1"]
        E4 --> F["finally-Teile (auch bei Fehler)"]
    end
```

Warum diese Reihenfolge?

- **Die begin-Teile laufen rückwärts**, damit jede Komponente bereit ist, bevor Zeilen ankommen. Wenn `tFixedFlowInput_1` seine Schleife öffnet, existieren `Helper_tReplaceNull_1` und die Tabellenausgabe von `tLogRow_1` bereits.
- **Die main-Teile laufen vorwärts**, weil jede Komponente mit der Zeile arbeitet, die die vorherige erzeugt hat.
- **Die end-Teile laufen vorwärts.** Die Input-Komponente schließt zuerst die Schleife; danach wissen die anderen Komponenten, dass keine Zeilen mehr kommen.

### Bedingte Ausgänge

`tSchemaComplianceCheck` deklariert `HAS_CONDITIONAL_OUTPUTS="true"`: Für jede Zeile füllt die Komponente entweder ihren Hauptausgang oder ihren Reject-Ausgang, nie beide. Ihr main-Teil setzt den jeweils anderen Ausgang auf `null`:

```java
row3 = null;
rsvUtil_tSchemaComplianceCheck_1.setRowValue_0(row1);
if (rsvUtil_tSchemaComplianceCheck_1.ifPassedThrough) {
    row3 = new row3Struct();
    row3.boolean_value = row1.boolean_value;
    ...
}
```

Wegen des Header-Flags setzt der Code-Generator die main-Teile aller nachfolgenden Komponenten in `if (row3 != null) { ... }` (Template `subtree_begin.javajet` von Studio). Eine Komponente, die Zeilen auslassen kann, etwa ein Filter, braucht dieses Flag; `tReplaceNull` füllt seinen Ausgang immer und braucht es nicht.

## 4.7 Rollen von Komponenten und die benötigten Teile

| Rolle | Beispiel | `STARTABLE` | begin | main | end | finally |
|---|---|---|---|---|---|---|
| Input (startet einen Flow) | `tFixedFlowInput`, `tJSONDocInputStream` | `true` | Quelle öffnen, **Schleife öffnen**, Ausgangszeile füllen | Meist leer | **Schleife schließen**, Quelle schließen | Quelle bei Fehler schließen |
| Verarbeitung (in einem Flow) | `tReplaceNull` | `false` | Vorbereiten | Zeile verarbeiten | Statistik | Selten |
| Output (beendet einen Flow) | `tLogRow` | `false` | Ziel öffnen | Zeile schreiben | Leeren, Ziel schließen | Ziel bei Fehler schließen |
| Iterierend | `tSQLScriptParser`, `tLoop` | `true` | **Schleife öffnen**, `globalMap`-Werte pro Iteration setzen | Meist leer | **Schleife schließen** | Selten |
| Eigenständig (ohne Flow) | `tJSONDocSave`, Verbindungskomponenten | `true` | Alles | Leer | Rückgabewerte | Bei Fehler schließen |

### Eine Input-Komponente öffnet die Schleife in begin und schließt sie in end

Der begin-Teil einer Input-Komponente endet **innerhalb** einer offenen Schleife. Der end-Teil beginnt mit der schließenden Klammer. Alles, was Studio dazwischen platziert (alle main-Teile des Flows), wird zum Schleifenrumpf.

`tSQLScriptParser` (eine iterierende Komponente) zeigt das Prinzip in seiner einfachsten Form. Das Ende von `tSQLScriptParser_begin.javajet`:

```jsp
    int count_<%=cid%> = <%=cid%>.getStatementCount();
    globalMap.put("<%=cid%>_STATEMENT_COUNT", count_<%=cid%>);
    for (int i_<%=cid%> = 0; i_<%=cid%> < count_<%=cid%>; i_<%=cid%>++) {
        globalMap.put("<%=cid%>_STATEMENT_INDEX", i_<%=cid%>);
        globalMap.put("<%=cid%>_STATEMENT_SQL", <%=cid%>.getStatementSQLAt(i_<%=cid%>));
        globalMap.put("<%=cid%>_STATEMENT_TYPE", <%=cid%>.getStatementTypeAt(i_<%=cid%>));
```

und die vollständige `tSQLScriptParser_end.javajet` (abgesehen von der `jet`-Direktive):

```jsp
    } // close for loop
```

Eine einzelne Template-Datei ist daher **für sich allein kein gültiges Java**. Erst die Kombination aus begin und end, zusammen mit allem, was dazwischen platziert wird, kompiliert. Kommentieren Sie jede Klammer, die über Teile hinweg öffnet oder schließt, wie oben gezeigt, damit der generierte Code lesbar bleibt.

### Die Ausgangszeile schreiben

Eine Input-Komponente füllt die Variable ihrer ausgehenden Verbindung, bevor die main-Teile laufen. Der Name dieser Variablen ist der Name der Verbindung:

```jsp
<%
    String outgoingConnName = null;
    List<? extends IConnection> outgoingConns = node.getOutgoingSortedConnections();
    if (outgoingConns != null && outgoingConns.size() > 0) {
        IConnection conn = outgoingConns.get(0);
        if (conn.getLineStyle().hasConnectionCategory(IConnectionCategory.DATA)) {
            outgoingConnName = conn.getName();
        }
    }
%>
```

Prüfen Sie immer, ob eine Verbindung existiert. Ein Anwender kann die Komponente platzieren, ohne ihren Ausgang zu verbinden, und das Template muss trotzdem gültigen Code erzeugen.

## 4.8 Variablennamen und die `cid`

Alle Teile aller Komponenten eines Subjobs landen in **einer Java-Methode** (siehe [6.5](06-template-to-job-code.md#65-aufbau-der-generierten-job-klasse)). Zwei Instanzen derselben Komponente in einem Subjob würden dieselben Variablen zweimal deklarieren, und der Job würde nicht kompilieren.

Die Lösung ist die `cid`, der eindeutige Name der Instanz (`node.getUniqueName()`): Jede Variable, jede Klasse und jeder `globalMap`-Schlüssel erhält ihn als Präfix oder Suffix.

```java
final class Helper_<%=cid%> { ... }
final Helper_<%=cid%> helper_<%=cid%> = new Helper_<%=cid%>();
int nb_line_<%=cid%> = 0;
globalMap.put("<%=cid%>_NB_LINE", nb_line_<%=cid%>);
```

Regeln:

- Hängen Sie an jede generierte Variable und lokale Klasse `_<%=cid%>` an.
- `globalMap`-Schlüssel beginnen mit `<%=cid%>_`. Für Rückgabewerte ist das Pflicht, weil Studio sie dem Anwender als `<cid>_<RETURN NAME>` anbietet.
- Im begin-Teil deklarierte Variablen sind in main und end sichtbar (dieselbe Methode, dieselbe Blockverschachtelung), aber **nicht in finally** (siehe [4.5](#45-der-finally-teil)).
- In main deklarierte Variablen sind nur im Schleifenrumpf einer Zeile sichtbar.

## 4.9 Fehlerbehandlung

### Exceptions

Der generierte Code eines Subjobs läuft in einem `try`-Block. Eine Exception, die ein beliebiger Teil wirft, beendet den Subjob: Studio verpackt sie in eine `TalendException`, die weiß, welche Komponente gerade lief. Dazu beginnt jeder Teil mit `currentComponent = "<cid>";` (von Studio geschrieben, nicht vom Template). Die Exception löst dann die Fehler-Konnektoren aus (`OnComponentError`, `OnSubjobError`, siehe Kapitel [5](05-connectors.md)) und beendet, wenn niemand sie behandelt, den Job mit einem Fehler.

### Das Muster „Die on error“

Viele Komponenten haben eine Checkbox `DIE_ON_ERROR`. Ist sie gesetzt, beendet ein Fehler den Subjob. Ist sie nicht gesetzt, meldet die Komponente den Fehler und macht weiter, zum Beispiel indem sie die Zeile an einen `REJECT`-Ausgang schickt.

```jsp
<% boolean dieOnError = "true".equals(ElementParameterParser.getValue(node, "__DIE_ON_ERROR__")); %>
    try {
        ...
    } catch (Exception e) {
        globalMap.put("<%=cid%>_ERROR_MESSAGE", e.getMessage());
<%  if (dieOnError) { %>
        throw e;
<%  } else { %>
        System.err.println("<%=cid%>: " + e.getMessage());
<%  } %>
    }
```

`<cid>_ERROR_MESSAGE` ist ein Standard-Rückgabewert. Studios eigene Komponenten setzen ihn, und `tSQLScriptParser` auch:

```java
} catch (Exception e) {
    globalMap.put("tSQLScriptParser_1_ERROR_MESSAGE", e.getMessage());
    throw e;
}
```

### Fehler zur Generierungszeit

Manche Konfigurationen sind ungültig, bevor der Job überhaupt läuft, zum Beispiel eine fehlende Verbindung oder ein leeres Pflichtfeld. Lassen Sie Studio möglichst viele davon über den Deskriptor abfangen: `REQUIRED="true"` an Parametern und `MIN_INPUT`/`MIN_OUTPUT` an Konnektoren lassen Studio die Komponente im Designer markieren.

Was der Deskriptor nicht ausdrücken kann, muss das Template behandeln. Lassen Sie dafür niemals den Generator-Code eine Exception werfen: Der Anwender sieht dann nur die Meldung von Studio, dass der Teil „can't generate any code“ (siehe [2.5](02-jet-code-generator.md#25-fehlersuche-in-templates)), und der eigentliche Grund steckt im Studio-Log. Besser ist es, für das fehlende Stück nichts zu generieren (wie `tReplaceNull`, wenn eine Verbindung fehlt) oder eine Anweisung zu generieren, die zur Laufzeit mit einer klaren Meldung scheitert.

---

Zurück: [3. Struktur einer Komponente](03-component-structure.md) · Weiter: [5. Konnektoren](05-connectors.md)
