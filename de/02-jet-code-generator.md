# 2. JET: ein Template-basierter Java-Code-Generator

## 2.1 Code, der Code schreibt

JET (Java Emitter Templates) ist eine Template-Engine aus dem Eclipse Modeling Framework (EMF). Ein JET-Template sieht ein wenig wie eine JSP-Seite aus: normaler Text, gemischt mit Java-Code. Der Unterschied liegt im Ergebnis. Eine JSP erzeugt HTML für einen Browser; ein Talend-JET-Template erzeugt **Java-Quellcode** für einen Job.

Ein JET-Template wird nicht interpretiert. Es wird zuerst **in eine Java-Klasse übersetzt** (bei Talend *Translator* genannt), und diese Klasse wird kompiliert. Ein Aufruf ihrer Methode `generate(...)` liefert den generierten Text.

```mermaid
flowchart LR
    T["tReplaceNull_end.javajet<br/>(Template)"] -->|JET-Übersetzung| G["TReplaceNullEndJava.java<br/>(Translator-Klasse)"]
    G -->|javac in Studio| C[TReplaceNullEndJava.class]
    C -->|"generate(node)"| J["Java-Code für eine<br/>Komponenteninstanz"]
    J --> K[Job-Klasse]
```

Daraus ergeben sich zwei Zeitpunkte, die man immer auseinanderhalten muss:

| | Generierungszeit | Laufzeit |
|---|---|---|
| Wann | Studio erzeugt den Quellcode des Jobs | Der Job läuft (in Studio, auf einem Server, in einem Container) |
| Wo | In Studio | In der JVM des Jobs |
| Was läuft | Der Code innerhalb von `<% %>` in den Templates | Der Code, den die Templates erzeugt haben |
| Worauf er zugreifen kann | Das Job-Design: Komponenten, Einstellungen, Schemas, Verbindungen | Daten, Dateien, Datenbanken, `globalMap`, Kontextvariablen |

## 2.2 JET-Syntax

Talend-Komponenten-Templates haben die Dateiendung `.javajet`. Sie verwenden vier Konstrukte.

### Direktive `<%@ jet ... %>`

Jedes Template beginnt mit einer `jet`-Direktive. In einer Komponente listet sie in der Regel nur die Imports auf, die der **Generator-Code** braucht:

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

Der JET-Standard kennt außerdem die Attribute `package` und `class`. Komponenten-Templates lassen sie weg: Studio wählt Paket und Klassennamen selbst (siehe [6.2](06-template-to-job-code.md#62-schritt-1-templates-werden-zu-translator-klassen)). Die Framework-Templates von Studio verwenden sie, außerdem eine Talend-Erweiterung, `skeleton="..."`, die eine Datei mit gemeinsamen Hilfsmethoden in die Translator-Klasse einfügt.

### Scriptlet `<% ... %>`

Java-Code, der **zur Generierungszeit** läuft. Er entscheidet, was generiert wird: Er liest Einstellungen, durchläuft Schemaspalten und prüft Verbindungen.

### Ausdruck `<%= ... %>`

Ein Java-Ausdruck, der **zur Generierungszeit** ausgewertet wird. Sein Wert wird in die Ausgabe geschrieben. So gelangen Namen und Einstellungen in den generierten Code.

### Template-Text

Alles außerhalb von `<% %>` wird unverändert in die Ausgabe kopiert. Das ist der Code, der im Job **laufen** wird.

### Ein vollständiges kleines Beispiel

Der end-Teil von `tReplaceNull` (`tReplaceNull_end.javajet`):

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

Für eine Komponenteninstanz mit dem Namen `tReplaceNull_1` lautet die Ausgabe:

```java
globalMap.put("tReplaceNull_1_NB_LINE",nb_line_tReplaceNull_1);
```

### Andere Dateien einbinden

`<%@ include file="..." %>` fügt vor der Übersetzung eine andere Template-Datei in die aktuelle ein. Die Komponenten von Studio nutzen das für gemeinsamen Code wie Logging-Hilfen. Verwenden Sie es in eigenen Komponenten mit Bedacht: Die eingebundene Datei muss unter dem angegebenen Pfad gefunden werden, und Testwerkzeuge wie `mock-talend-javajet` unterstützen es nicht (siehe [8.6](08-build-tests-maven.md#86-test-der-jet-templates-ohne-studio)).

## 2.3 Zwei Java-Ebenen in einer Datei

Die Hauptschwierigkeit von JET besteht darin, dass eine Datei **zwei ineinander verschränkte Java-Programme** enthält: den Generator (innerhalb von `<% %>`) und den generierten Code (außerhalb). Beide sind Java, beide verwenden `if` und `for`, und beide verwenden womöglich ähnliche Namen.

Betrachten Sie diesen Ausschnitt aus `tReplaceNull_begin.javajet`:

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

- Die `for`-Schleife läuft **einmal zur Generierungszeit**. Sie erzeugt **eine Codezeile pro Spalte**. Der generierte Job enthält an dieser Stelle keine Schleife.
- `columnName` ist eine Generator-Variable. Im generierten Code wird sie durch den echten Spaltennamen ersetzt, zum Beispiel `output_row.customer_name = ...`.
- `output_row` und `coalesce(...)` existieren nur im generierten Code.

### Die Ebenen auseinanderhalten

- Lesen Sie die `<% %>`-Teile als „das Programm, das schreibt“ und alles andere als „das, was geschrieben wird“.
- Verwenden Sie unterschiedliche Namensstile: Talend-Templates verwenden im Generator üblicherweise einfache Namen (`cid`, `columnName`) und für jede Variable im generierten Code ein Suffix `<%=cid%>` (`nb_line_<%=cid%>`).
- Halten Sie den Generator-Code nach Möglichkeit am Anfang des Templates: erst alle Einstellungen lesen, dann die Ausgabe schreiben.
- Schauen Sie sich im Zweifel den generierten Code an (Studio: Reiter *Code* des Jobs).

### Häufige Fehler

| Fehler | Auswirkung | Abhilfe |
|---|---|---|
| Eine Generator-Variable steht im Template-Text ohne `<%= %>` | Der Variablenname erscheint wörtlich im Job-Code, der dann nicht kompiliert | `<%=name%>` schreiben |
| Ein Java-String wird ohne Anführungszeichen ausgegeben | `String s = Hello;` im Job | Anführungszeichen im Template-Text ausgeben: `"<%=value%>"`, aber nur für festen Text, siehe nächste Zeile |
| Eine Einstellung vom Typ `TEXT` wird in Anführungszeichen gesetzt | `"\"abc\""` oder `"context.file"` statt des Werts | Textfelder enthalten bereits einen Java-Ausdruck (`"abc"`, `context.file`); fügen Sie sie **ohne** zusätzliche Anführungszeichen ein |
| Eine `{` wird in einem `<% %>`-Block geöffnet, und der Template-Text zwischen zwei Blöcken ist nicht ausgeglichen | JET-Kompilierfehler oder Code im falschen Zweig | Generator-Klammern und generierte Klammern sichtbar trennen; lange Blöcke kommentieren (`<% } // for columns %>`) |
| Eine generierte Variable hat kein `cid`-Suffix | Zwei Instanzen der Komponente in einem Subjob erzeugen Fehler „duplicate variable“ | Immer ein Suffix anhängen: `nb_line_<%=cid%>` |
| `%>` innerhalb eines Java-Strings im Template-Text | JET beendet das Scriptlet zu früh | Die Zeichenfolge vermeiden oder aufteilen: `"%" + ">"` |

Das Plugin aus Kapitel 8 prüft, ob `<%` und `%>` ausgeglichen sind, und findet die letzte Fehlerart, bevor Studio es tut.

## 2.4 Der Blick des Generators auf den Job

Jedes Template erhält ein Objekt, `argument`. Für Komponenten-Templates ist es ein `CodeGeneratorArgument`, und dessen `getArgument()` liefert den **Knoten** (node): die Komponenteninstanz im Job, vom Typ `INode`.

```java
CodeGeneratorArgument codeGenArgument = (CodeGeneratorArgument) argument;
INode node = (INode) codeGenArgument.getArgument();
String cid = node.getUniqueName();      // z. B. "tReplaceNull_1"
```

Über den Knoten kann der Generator alles lesen, was der Anwender im Job eingerichtet hat:

| Information | Zugriff |
|---|---|
| Eindeutiger Name der Instanz | `node.getUniqueName()` |
| Wert eines Parameters (als Text) | `ElementParameterParser.getValue(node, "__PARAM_NAME__")` |
| Ein Tabellen-Parameter | `(List<Map<String, String>>) ElementParameterParser.getObjectValue(node, "__TABLE_NAME__")` |
| Das Schema bzw. die Schemas | `node.getMetadataList()` → `IMetadataTable` → `getListColumns()` |
| Eingehende Verbindungen | `node.getIncomingConnections()` |
| Ausgehende Verbindungen | `node.getOutgoingSortedConnections()`, `node.getOutgoingConnections(EConnectionType.FLOW_MAIN)` |
| Der Name einer Row-Verbindung | `connection.getName()`, z. B. `row1` |
| Der Job | `node.getProcess()` |

Parameternamen werden mit zwei Unterstrichen auf jeder Seite geschrieben: Der Parameter `IGNORE_NULL_VALUE_IN_KEYS` aus dem Deskriptor wird als `"__IGNORE_NULL_VALUE_IN_KEYS__"` gelesen.

Die Werte kommen so zurück, wie der Anwender sie eingegeben hat. Eine Checkbox liefert `"true"` oder `"false"`. Ein Textfeld liefert einen **Java-Ausdruck**: `"abc"` einschließlich der Anführungszeichen, oder `context.inputDir + "/file.txt"`. Deshalb werden Textwerte ohne zusätzliche Anführungszeichen in den generierten Code eingefügt.

Anhang [B](appendix-b-api-reference.md) listet die wichtigsten Methoden auf.

## 2.5 Fehlersuche in Templates

Fehler in Templates zeigen sich zu zwei unterschiedlichen Zeitpunkten, und sie sehen sehr unterschiedlich aus.

### Fehler zur Generierungszeit

Wenn die Translator-Klasse eines Templates nicht kompiliert oder eine Exception wirft, kann Studio diesen Teil nicht generieren. Der Code des Jobs enthält dann eine Meldung statt des Codes:

```
The begin part of tMyComponent_1 compile with error, it can't generate any code, please check and correct it.
```

Dieser Text stammt aus dem Template `default_template.javajet` von Studio. Der eigentliche Fehler steht im Studio-Log (*Window → Show View → Error Log*, oder die Datei `.log` im Ordner `.metadata` des Workspace).

### Fehler im generierten Code

Wenn das Template funktioniert, aber falsches Java schreibt, kompiliert der Job nicht. Studio markiert den Fehler im Reiter *Code* des Jobs. Suchen Sie dort nach den Kommentaren, die Studio um jeden Teil setzt:

```java
/**
 * [tReplaceNull_1 main ] start
 */
...
/**
 * [tReplaceNull_1 main ] stop
 */
```

Mit diesen Markierungen finden Sie den Code einer Komponente und eines Teils schnell und können ihn mit dem Template vergleichen.

### Fehler früher finden

Beide Fehlerarten lassen sich ohne Studio in einem Unit-Test finden: Kapitel [8.6](08-build-tests-maven.md#86-test-der-jet-templates-ohne-studio) zeigt, wie `mock-talend-javajet` Templates in einem normalen Maven-Build übersetzt, kompiliert und ausführt.

---

Zurück: [1. Einführung](01-introduction.md) · Weiter: [3. Struktur einer Komponente](03-component-structure.md)
