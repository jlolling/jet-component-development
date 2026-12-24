# 6. Vom JET-Template zum Job-Code

## 6.1 Überblick über die Verarbeitungskette

Zwischen einer `.javajet`-Datei und einem laufenden Job liegen zwei getrennte Schritte, die zu verschiedenen Zeitpunkten stattfinden:

1. **Template-Übersetzung** (wenn Studio die Komponenten lädt): Jedes Template wird zu einer Java-Klasse, dem *Translator*, die kompiliert und zwischengespeichert wird.
2. **Generierung des Job-Codes** (jedes Mal, wenn ein Job gespeichert, ausgeführt oder gebaut wird): Der Code-Generator durchläuft den Job, ruft die Translatoren aller Komponenten zusammen mit Studios eigenen Framework-Templates auf und fügt die Ausgabe zu einer Java-Klasse zusammen.

```mermaid
flowchart TB
    subgraph T["Schritt 1: beim Laden der Komponenten"]
        direction LR
        J1["tReplaceNull_begin.javajet<br/>tReplaceNull_main.javajet<br/>tReplaceNull_end.javajet"] -->|"JET-Übersetzung<br/>(TalendJETCompiler)"| J2["TReplaceNullBeginJava.java<br/>TReplaceNullMainJava.java<br/>TReplaceNullEndJava.java"]
        J2 -->|javac| J3["Translator-Klassen<br/>(Cache in .JETEmitters)"]
    end
    subgraph G["Schritt 2: für jeden Job"]
        direction LR
        P["Job-Design<br/>(Knoten, Verbindungen)"] --> CG["Code-Generator<br/>(CodeGenerator)"]
        FW["Framework-Templates<br/>header, subprocess_header,<br/>component_part_header … footer"] --> CG
        J3 --> CG
        CG --> JC["test_tReplaceNull.java"]
    end
    JC -->|javac + Bibliotheken aus IMPORTS| R["Lauffähiger Job"]
```

## 6.2 Schritt 1: Templates werden zu Translator-Klassen

Studio übersetzt jedes Template mit einem JET-Compiler (Klasse `TalendJETCompiler` im Plugin `org.talend.designer.codegen`). Das Ergebnis ist eine gewöhnliche Java-Klasse mit einer Methode, `generate(Object argument)`, die den generierten Code als `String` zurückgibt.

### Paket und Klassenname

Komponenten-Templates nennen weder Paket noch Klasse. Studio leitet beides ab:

- **Paket:** `org.talend.designer.codegen.translators.<familie>`, wobei `<familie>` die erste Palettenfamilie der Komponente in Kleinbuchstaben ist, Sonderzeichen ersetzt durch `_` (`Processing` → `processing`, `Custom Code` → `custom_code`, `Logs & Errors` → `logs_errors`).
- **Klasse:** der Komponentenname mit großem Anfangsbuchstaben, der Name des Teils und `Java`: `tReplaceNull` + `end` → `TReplaceNullEndJava`.

Daher kommt die Bezeichnung *Translator*.

### So sieht ein Translator aus

Das Template `tReplaceNull_end.javajet`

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

wird übersetzt in:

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

Die Übersetzung ist mechanisch:

| Template | Translator |
|---|---|
| `imports="..."` | `import`-Anweisungen |
| Template-Text | Konstanten `TEXT_1`, `TEXT_2` …, angehängt mit `stringBuffer.append(TEXT_n)` |
| `<% Code %>` | Der Code, unverändert in `generate()` kopiert |
| `<%= Ausdruck %>` | `stringBuffer.append(Ausdruck)` |
| `argument` | Der Parameter von `generate()` |

Wer einen Translator liest, versteht viele JET-Fehler auf einen Schlag. Ein `<% } %>`, das einen in einem anderen Scriptlet geöffneten Block schließt, ist schlicht eine `}` in `generate()`; fehlt sie, kompiliert `generate()` nicht. Eine in einem Scriptlet deklarierte lokale Variable ist eine lokale Variable von `generate()` und in allen späteren Scriptlets desselben Templates sichtbar, aber nicht in anderen Templates derselben Komponente: begin, main und end sind getrennte Klassen.

### Wo die Translatoren zwischengespeichert werden

Studio hält die Translatoren in einem versteckten Projekt im Workspace:

```
<workspace>/.JETEmitters/
├── src/org/talend/designer/codegen/translators/processing/TReplaceNullEndJava.java
├── runtime/org/talend/designer/codegen/translators/processing/TReplaceNullEndJava.class
└── JetPersistenceJAVA          (Verzeichnis der übersetzten Templates)
```

Beim Start von Studio oder beim Neuladen der Komponenten prüft Studio, welche Templates sich geändert haben, und übersetzt nur diese. Ist eine Übersetzung veraltet, schließen Sie Studio und löschen Sie `.JETEmitters`; Studio übersetzt dann beim nächsten Start alle Templates neu (was eine Weile dauert).

Die `.java`-Dateien in `src/` helfen, wenn ein Template nicht kompiliert: Das Fehlerlog von Studio nennt eine Zeile im Translator, und der Quellcode des Translators zeigt, zu welchem Template-Code sie gehört.

## 6.3 Schritt 2: Der Code-Generator durchläuft den Job

Wenn ein Job generiert wird, arbeitet der `CodeGenerator` von Studio auf einem vorbereiteten Modell des Jobs:

1. **Aufteilen in Subjobs.** Der Job wird in *Subtrees* (Klasse `NodesSubTree`) zerlegt: Jeder Subtree ist ein Subjob und beginnt an einer Komponente ohne eingehende Row- oder Iterate-Verbindung. Row- und Iterate-Verbindungen bleiben innerhalb eines Subtrees; Trigger (OnSubjobOk, OnComponentOk, RunIf, Fehler-Trigger) verbinden Subtrees.
2. **Den Kopf der Klasse generieren** (Template `header.javajet`): Paket, Imports, Klassendeklaration, die Row-Structs, die Fehlerbehandlungsmethoden.
3. **Für jeden Subtree eine Methode generieren** (Templates `subprocess_header.javajet` … `subprocess_footer.javajet`). Innerhalb der Methode wird der Code aller Komponenten in der Verschachtelungsreihenfolge aus [4.6](04-code-parts.md#46-die-verschachtelung-eines-flows) generiert.
4. **Den Fuß der Klasse generieren** (Template `footer.javajet`): `main()`, `runJob()`, `runJobInTOS()` mit den Aufrufen der ersten Subjobs, Kontextbehandlung.

Für jeden Teil einer Komponente tut der Code-Generator drei Dinge:

```mermaid
flowchart LR
    H["component_part_header.javajet<br/>Markierungskommentar, currentComponent,<br/>Statistik, Startzeit"] --> C["Translator der Komponente<br/>z. B. TReplaceNullBeginJava.generate()"] --> F["component_part_footer.javajet<br/>Markierungskommentar, Endzeit,<br/>Aufrufe für OnComponentOk / RunIf"]
```

Er baut ein `CodeGeneratorArgument` mit dem Knoten, dem Teil (`ECodePart.BEGIN`, `MAIN`, `END`, `FINALLY` …) und einigen Schaltern (Statistik, Tracing, Multithreading) und übergibt es den Translatoren. Das ist das `argument`, das die Templates erhalten.

Zwischen die Teile verschiedener Komponenten fügt der Generator ein:

- `subtree_begin.javajet` / `subtree_end.javajet`: das `if (rowX != null) {` … `}` um Zweige hinter Komponenten mit bedingten Ausgängen,
- `close_blocks_code.javajet`: schließende Klammern für Blöcke, die das Framework geöffnet hat,
- `iterate_subprocess_header.javajet` / `iterate_subprocess_footer.javajet`: die Thread-Behandlung für parallele Iterationen.

### Reihenfolge der Generierung innerhalb eines Subjobs

Für den Subjob von `test_tReplaceNull` erzeugt der Generator (Zeilennummern der generierten Datei):

| Zeile | Teil |
|---|---|
| 3899 | `tLogRow_1 begin` |
| 4139 | `tReplaceNull_1 begin` |
| 4205 | `tSchemaComplianceCheck_1 begin` |
| 4406 | `tFixedFlowInput_1 begin` (öffnet die Schleife) |
| 4499 | `tFixedFlowInput_1 main` |
| 4541 | `tSchemaComplianceCheck_1 main` |
| 4606 | `tReplaceNull_1 main` (innerhalb von `if (row3 != null)`) |
| 4650 | `tLogRow_1 main` |
| 4888 | `tFixedFlowInput_1 end` (schließt die Schleife) |
| 4918 | `tSchemaComplianceCheck_1 end` |
| 4943 | `tReplaceNull_1 end` |
| 4970 | `tLogRow_1 end` |
| 5045 – 5108 | finally-Teile, in derselben Reihenfolge wie die end-Teile |

Zwischen den main- und end-Teilen gibt es für jede Komponente außerdem die Teile `process_data_begin` und `process_data_end`. Studio generiert sie selbst; bei den meisten Komponenten enthalten sie nur den Markierungskommentar und `currentComponent`.

## 6.4 Framework-Templates

Die Framework-Templates sind Teil von Studio und liegen im Ordner `jet_stub` des Plugins `org.talend.designer.codegen`. Sie sind JET-Templates wie die einer Komponente und werden genauso übersetzt.

| Template | Erzeugt |
|---|---|
| `header.javajet` | Paket, Imports, Klassendeklaration, Felder (`globalMap`, `ok_Hash`, `start_Hash` …), die Klasse `TalendException`, die Methoden `<cid>_error()` und `<cid>_onSubJobError()` |
| `subprocess_header.javajet` | Beginn einer Subjob-Methode: `public void <Start>Process(final java.util.Map<String, Object> globalMap)`, `resourceMap`, `try {` |
| `component_part_header.javajet` | Vor jedem Teil: Markierungskommentar `[cid part ] start`, `currentComponent = "<cid>";`, `ok_Hash`/`start_Hash` in begin, Statistik |
| `component_part_footer.javajet` | Nach jedem Teil: Markierungskommentar `stop`, `ok_Hash`/`end_Hash` in end, die Aufrufe der Ziele von OnComponentOk und RunIf nach dem end-Teil |
| `subtree_begin.javajet`, `subtree_end.javajet` | Zweige für bedingte Ausgänge |
| `close_blocks_code.javajet` | Schließende Klammern von Framework-Blöcken |
| `subprocess_footer.javajet` | Ende einer Subjob-Methode: Aufrufe für OnSubjobOk, `catch`, `finally` mit den finally-Teilen aller Komponenten |
| `iterate_subprocess_header.javajet`, `iterate_subprocess_footer.javajet` | Threads für parallele Iteration |
| `footer.javajet` | `main()`, `runJob()`, `runJobInTOS()`, Laden des Kontexts, Aufrufe von tPrejob, den ersten Subjobs und tPostjob |
| `default_template.javajet` | Der Text „The … part of … compile with error …“, der verwendet wird, wenn der Translator einer Komponente scheitert |

Diese Templates ändern Sie nicht. Wer sie kennt, versteht Code im Job, der aus keiner Komponente stammt.

## 6.5 Aufbau der generierten Job-Klasse

Eine generierte Job-Klasse, zum Beispiel `test_tJSONDocOutput_null_empty.java`, ist so aufgebaut:

```java
package <project>.test_tjsondocoutput_null_empty_0_1;     // Projektname in Kleinbuchstaben, Jobname, Version

import routines.*;
...

public class test_tJSONDocOutput_null_empty implements TalendJob {
    // Felder: context, globalMap, ok_Hash, start_Hash, end_Hash, status, errorCode …

    private class TalendException extends Exception { ... }      // kennt currentComponent

    // Fehlerbehandlung, eine Methode pro Komponente (header.javajet)
    public void tJSONDocOpen_1_error(Exception exception, String errorComponent, Map<String, Object> globalMap) ...
    public void tFixedFlowInput_1_error(...) ...
    public void tJSONDocOutput_1_error(...) ...
    public void tJSONDocSave_1_error(...) ...

    // Subjob-Fehlerbehandlung, eine Methode pro Subjob
    public void tJSONDocOpen_1_onSubJobError(...) ...
    public void tFixedFlowInput_1_onSubJobError(...) ...
    public void tJSONDocSave_1_onSubJobError(...) ...

    // eine Methode pro Subjob
    public void tJSONDocOpen_1Process(final Map<String, Object> globalMap) throws TalendException {
        ... begin / main / end von tJSONDocOpen_1 ...
        tFixedFlowInput_1Process(globalMap);                 // OnSubjobOk
        ... finally von tJSONDocOpen_1 ...
    }

    public static class row1Struct implements ... { ... }   // Row-Struct der Verbindung row1

    public void tFixedFlowInput_1Process(final Map<String, Object> globalMap) throws TalendException {
        ... tJSONDocOutput_1 begin, tFixedFlowInput_1 begin (Schleife) ...
        ... main-Teile ...
        ... end-Teile ...
        tJSONDocSave_1Process(globalMap);                    // OnSubjobOk
        ... finally-Teile ...
    }

    public void tJSONDocSave_1Process(final Map<String, Object> globalMap) throws TalendException { ... }

    // footer.javajet
    public static void main(String[] args) { ... runJobInTOS(args) ... }
    public String[][] runJob(String[] args) { ... }          // wird von tRunJob verwendet
    public int runJobInTOS(String[] args) {
        ... Argumente auswerten, Kontext laden ...
        try {
            tJSONDocOpen_1Process(globalMap);                // erster Subjob
        } catch (TalendException e_tJSONDocOpen_1) {
            globalMap.put("tJSONDocOpen_1_SUBPROCESS_STATE", -1);
            e_tJSONDocOpen_1.printStackTrace();               // startet die Fehlerbehandlung
        }
        ... Abschlussstatistik, Exit-Code zurückgeben ...
    }
}
```

Die wichtigsten Punkte:

- **Eine Methode pro Subjob**, benannt `<erste Komponente>Process`. Alle Komponenten eines Subjobs teilen sich diese Methode; deshalb ist das `cid`-Suffix an Variablen notwendig.
- **Der Zustand eines Subjobs** steht in der `globalMap` als `<Start>_SUBPROCESS_STATE`: `0` während er läuft, `1` wenn er fertig ist, `-1` nach einem Fehler.
- **`runJobInTOS`** ruft nur die Subjobs auf, die nicht Ziel eines Triggers sind (dazu die besonderen Subjobs von tPrejob und tPostjob, die zuerst bzw. zuletzt kommen). Alle anderen Subjobs werden über die Trigger-Aufrufe in den Methoden erreicht.
- **Die Fehlerbehandlung** läuft über `TalendException.printStackTrace()`. Die Methode sucht per Reflection die Methode `<currentComponent>_error` und ruft sie auf; diese startet das Ziel von OnComponentError oder, falls es keines gibt, die Methode `_onSubJobError` des Subjobs.

## 6.6 Durchgang: tReplaceNull vom Template bis in den Job

Zusammengesetzt für `tReplaceNull_1` in `test_tReplaceNull`:

**1. Template** `tReplaceNull_end.javajet` (siehe [6.2](#so-sieht-ein-translator-aus)).

**2. Translator** `TReplaceNullEndJava`, einmal kompiliert, wenn Studio die Komponente lädt.

**3. Code-Generierung.** Der Code-Generator erreicht `tReplaceNull_1` in der end-Phase des Subjobs `tFixedFlowInput_1`. Er ruft auf:

- `ComponentPartHeader.generate(...)` mit dem Knoten und `ECodePart.END`,
- `TReplaceNullEndJava.generate(...)` mit demselben Argument,
- `ComponentPartFooter.generate(...)`.

**4. Ergebnis** in `test_tReplaceNull.java`:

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

Der begin-Teil erhält denselben Rahmen, und vor dem eigenen Code der Komponente zusätzlich eine Initialisierung durch das Framework:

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

`ok_Hash` und `end_Hash` verwendet Studio für Statistiken und für den Laufbericht des Jobs. Beachten Sie, dass auch das Framework Variablen mit der `cid` deklariert (`tos_count_tReplaceNull_1`); vermeiden Sie diese Namen in Ihrem eigenen Code.

## 6.7 Kompilieren und Verpacken des Jobs

### In Studio

Studio schreibt die generierte Klasse in ein Maven-Projekt innerhalb des Workspace (ab Talend 7):

```
<workspace>/<PROJECT>/poms/jobs/process/<ordner>/<job>_<version>/
└── src/main/java/<project>/<job>_<version>/<Job>.java
```

Die Bibliotheken, die die Komponenten unter `CODEGENERATION/IMPORTS` deklarieren, werden als Abhängigkeiten hinzugefügt, zusammen mit Talends eigenen Bibliotheken und den Routinen. Studio kompiliert die Klasse und führt sie in einer eigenen JVM aus.

### Build und Export

*Build Job* erzeugt ein Archiv mit:

- dem kompilierten Job als Jar,
- allen Bibliotheken aus den `IMPORTS` aller verwendeten Komponenten, in einem Ordner `lib`,
- Startskripten (`.sh`, `.bat`), die alle Jars in den Klassenpfad setzen und `main()` aufrufen.

Deshalb fällt ein fehlender oder falscher `IMPORT` in Studio oft nicht auf (wo das Jar zufällig im Klassenpfad liegt) und scheitert erst im exportierten Job mit einem `NoClassDefFoundError`. Werden die `IMPORTS` aus den Maven-Abhängigkeiten erzeugt, wie in Kapitel [8](08-build-tests-maven.md) beschrieben, kann das nicht passieren.

---

Zurück: [5. Konnektoren](05-connectors.md) · Weiter: [7. Bewährte Vorgehensweisen](07-best-practices.md)
