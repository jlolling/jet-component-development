# 3. Struktur einer Komponente

## 3.1 Ordneraufbau und Namenskonventionen

Eine Komponente ist ein Ordner. Der Ordnername ist der Name der Komponente, und jede Datei darin beginnt mit diesem Namen:

```
tReplaceNull/
├── tReplaceNull_java.xml                 Deskriptor (Pflicht)
├── tReplaceNull_begin.javajet            Code-Teil „begin“
├── tReplaceNull_main.javajet             Code-Teil „main“
├── tReplaceNull_end.javajet              Code-Teil „end“
├── tReplaceNull_finally.javajet          Code-Teil „finally“ (optional, hier nicht verwendet)
├── tReplaceNull_messages.properties      Beschriftungen (Pflicht)
├── tReplaceNull_messages_de.properties   deutsche Beschriftungen (optional)
├── tReplaceNull_messages_fr.properties   französische Beschriftungen (optional)
├── tReplaceNull_icon32.png               Icon, 32 × 32 Pixel
└── *.jar                                 Bibliotheken (vom Build hinzugefügt, siehe Kapitel 8)
```

Regeln:

- Der Name beginnt per Konvention mit einem kleinen `t`, gefolgt von einem Großbuchstaben (`tReplaceNull`, `tSQLScriptParser`).
- Der Name muss unter allen Komponenten, die Studio kennt, eindeutig sein, einschließlich der mitgelieferten. Wählen Sie einen Namen, der nicht mit einer künftigen Talend-Komponente kollidieren kann.
- Es sind nur die Code-Teile vorhanden, die die Komponente braucht. Eine Komponente ohne `_main.javajet` hat einfach keinen main-Teil.
- Das Suffix `_java` in `_java.xml` steht für den Java-Code-Generator (ältere Studio-Versionen hatten auch einen Perl-Generator).

## 3.2 Der Deskriptor `<name>_java.xml`

Der Deskriptor teilt Studio alles über die Komponente mit, was kein Code ist: wo sie in der Palette erscheint, wie sie verbunden werden kann, welche Einstellungen sie hat, welche Bibliotheken sie braucht und welche Werte sie zurückgibt.

Hier der Deskriptor von `tReplaceNull`, gekürzt:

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

Allgemeine Eigenschaften der Komponente. Die wichtigsten Attribute:

| Attribut | Bedeutung |
|---|---|
| `VERSION`, `RELEASE_DATE` | Werden in Studio angezeigt. Pflegt der Build, nicht Sie von Hand (siehe [8.4](08-build-tests-maven.md#84-das-maven-plugin-für-komponenten)). |
| `STARTABLE` | `true`, wenn die Komponente einen Subjob starten kann, also die erste Komponente eines Subjobs sein darf. Input- und eigenständige Komponenten sind startbar; `tReplaceNull` braucht einen eingehenden Flow und ist es nicht. |
| `HAS_CONDITIONAL_OUTPUTS` | `true`, wenn die Komponente nicht für jede Zeile jeden Ausgang füllt (zum Beispiel ein Filter mit den Ausgängen `FILTER` und `REJECT`). Der Code-Generator umschließt dann den Code jedes Ausgangszweigs mit `if (rowX != null) { ... }`. |
| `SCHEMA_AUTO_PROPAGATE` | Studio kopiert das Eingangsschema ins Ausgangsschema, wenn eine Verbindung gezogen wird. |
| `DATA_AUTO_PROPAGATE` | Werte von Eingangsspalten werden automatisch in gleichnamige Ausgangsspalten kopiert. |
| `AUTHOR`, `STATUS`, `COMPATIBILITY`, `PLATEFORM` | Nur informativ. `PLATEFORM` wird bei Talend so geschrieben. |

### FAMILIES

Der Ordner bzw. die Ordner in der Palette. Eine Komponente kann in mehreren Familien erscheinen; Unterordner werden mit `/` getrennt, zum Beispiel `Databases/PostgreSQL`. Die Familie bestimmt auch das Java-Paket der Translator-Klassen (siehe [6.2](06-template-to-job-code.md#62-schritt-1-templates-werden-zu-translator-klassen)).

### DOCUMENTATION

Eine URL, die Studio öffnet, wenn der Anwender Hilfe zur Komponente aufruft.

### CONNECTORS

Welche Verbindungen die Komponente annimmt und anbietet, und wie viele. Das ist das Thema von Kapitel [5](05-connectors.md). Kurz gesagt:

```xml
<CONNECTOR CTYPE="FLOW" MAX_INPUT="1" MAX_OUTPUT="1"/>
```

bedeutet: höchstens eine eingehende und eine ausgehende Row-Verbindung. `MAX_*="0"` verbietet die Verbindung. Fehlt eine Grenze, gibt es keine Begrenzung.

### PARAMETERS und ADVANCED_PARAMETERS

Die Einstellungen der Komponente. `PARAMETERS` erscheinen im Reiter *Basic settings*, `ADVANCED_PARAMETERS` im Reiter *Advanced settings*. Jeder Parameter hat:

- `NAME`: den Schlüssel, in den Templates als `__NAME__` verwendet und in der Messages-Datei als `NAME.NAME`.
- `FIELD`: die Art des Eingabeelements.
- `NUM_ROW`: die Zeile im Einstellungsreiter. Parameter mit derselben `NUM_ROW` stehen nebeneinander.
- optional `REQUIRED`, `GROUP`, `SHOW_IF`, `NOT_SHOW_IF`, `READONLY`, `DEFAULT`.

Die meistverwendeten Feldtypen:

| FIELD | Oberfläche | Wert, den das Template sieht |
|---|---|---|
| `TEXT`, `MEMO`, `MEMO_JAVA`, `MEMO_SQL`, `FILE`, `DIRECTORY`, `PASSWORD` | Texteingabe | Ein **Java-Ausdruck**, wie eingegeben: `"abc"` mit Anführungszeichen, `context.dir`, `42` |
| `CHECK` | Checkbox | `"true"` oder `"false"` |
| `CLOSED_LIST` | Auswahlliste mit festen Werten | Der `VALUE` des gewählten Eintrags (nicht sein `NAME`) |
| `COMPONENT_LIST` | Auswahlliste der Komponenten im Job | Der eindeutige Name, zum Beispiel `tJSONDocOpen_1` |
| `TABLE` | Tabelle mit eigenen Spalten | `List<Map<String, String>>` über `getObjectValue` |
| `SCHEMA_TYPE` | Schema-Editor | Wird über `node.getMetadataList()` gelesen |
| `LABEL` | Reiner Text | Wird von Templates nicht verwendet |

Eine `TABLE` mit `BASED_ON_SCHEMA="true"` erhält automatisch eine Zeile pro Schemaspalte. `tReplaceNull` nutzt das: Jede Spalte des Schemas bekommt eine Zeile mit einer Checkbox `ENABLED` und einem Textfeld `REPLACEMENT`.

#### SHOW_IF

`SHOW_IF` blendet einen Parameter abhängig von den Werten anderer Parameter ein oder aus:

```xml
<PARAMETER NAME="SCRIPT_FILE" FIELD="FILE" NUM_ROW="10" SHOW_IF="READ_FROM_FILE == 'true'">
```

Bedingungen lassen sich mit `and`, `or` und Klammern kombinieren. `SHOW_IF` kann nur andere Parameter betrachten, nicht den Job.

> **Wichtig:** Ein ausgeblendeter Parameter behält seinen Wert. Liest das Template ihn, ohne dieselbe Bedingung zu prüfen, kann eine ausgeblendete Einstellung den generierten Code trotzdem verändern. **Ein durch sein `SHOW_IF` ausgeblendeter Parameter darf keine Wirkung haben**: Das Template muss dieselbe Bedingung prüfen wie das `SHOW_IF`.

`tSQLScriptParser` hält sich an diese Regel: Die Komponente liest `SCRIPT_FILE` nur, wenn `READ_FROM_FILE` gesetzt ist:

```jsp
<%  if (readFromFile) { %>
    java.io.File scriptfile_<%=cid%> = new java.io.File(<%=file%>);
    ...
<%  } else { %>
    <%=cid%>.parseScript(<%=sqlScript%>);
<%  } %>
```

### CODEGENERATION / IMPORTS

Die Bibliotheken (Jar-Dateien), die der generierte Code braucht. Studio fügt sie dem Klassenpfad jedes Jobs hinzu, der die Komponente verwendet, und dem exportierten Job.

```xml
<CODEGENERATION>
  <IMPORTS>
    <IMPORT NAME="jlo-talendcomp-excel" MODULE="jlo-talendcomp-excel-13.5.jar"
            MVN="mvn:de.jlo.talendcomp/jlo-talendcomp-excel/13.5" REQUIRED="true"/>
    ...
  </IMPORTS>
</CODEGENERATION>
```

`tReplaceNull` hat eine leere Liste: Ihr generierter Code verwendet nur das JDK und Talends eigene Routinen. Diese Liste von Hand zu pflegen ist fehleranfällig; das Maven-Plugin erzeugt sie aus den Abhängigkeiten des Projekts (siehe [8.4](08-build-tests-maven.md#84-das-maven-plugin-für-komponenten)).

### RETURNS

Werte, die die Komponente in der `globalMap` für andere Komponenten veröffentlicht, zum Beispiel die Anzahl verarbeiteter Zeilen:

```xml
<RETURN NAME="NB_LINE" TYPE="id_Integer" AVAILABILITY="AFTER"/>
```

Studio bietet sie dem Anwender in der Ansicht *Outline* und in der Autovervollständigung an, als `((Integer)globalMap.get("tReplaceNull_1_NB_LINE"))`. Das Template muss den Wert tatsächlich unter dem Schlüssel `<cid>_<NAME>` in die `globalMap` schreiben: `tReplaceNull_end.javajet` tut das mit `globalMap.put("<%=cid %>_NB_LINE", ...)`.

`AVAILABILITY` sagt dem Anwender, wann der Wert gültig ist:

- `AFTER`: nachdem die Komponente fertig ist (geschrieben im end-Teil).
- `FLOW`: während Zeilen oder Iterationen verarbeitet werden (geschrieben im begin- oder main-Teil, für jede Zeile oder Iteration). `tSQLScriptParser` veröffentlicht `STATEMENT_SQL` und `STATEMENT_TYPE` auf diese Weise für jede Iteration.

## 3.3 Messages, Icons und der Komponenten-Cache

### `_messages.properties`

Jeder Parameter, jede Tabellenspalte, jede Gruppe und jeder Rückgabewert braucht eine Beschriftung. Die Schlüssel folgen den Parameternamen:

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

| Schlüssel | Verwendet für |
|---|---|
| `LONG_NAME` | Tooltip in der Palette. Pflicht; das Maven-Plugin prüft ihn. |
| `<PARAM>.NAME` | Beschriftung eines Parameters |
| `<TABLE>.ITEM.<COLUMN>` | Überschrift einer Tabellenspalte |
| `<GROUP>.NAME` | Titel einer Parametergruppe |
| `<RETURN>.NAME` | Beschriftung eines Rückgabewerts |
| `<PARAM>.ITEM.<ITEM>` | Beschriftung eines Eintrags einer `CLOSED_LIST` |

Übersetzungen sind eigene Dateien mit dem Sprachcode: `_messages_de.properties`, `_messages_fr.properties`. Studio verwendet die Datei, die zur Sprache der Oberfläche passt, und fällt sonst auf die Standarddatei zurück.

### Icon

`<name>_icon32.png`, 32 × 32 Pixel, angezeigt in der Palette und im Job. Bewahren Sie die Bildquelle (zum Beispiel `.psd` oder `.xcf`) im Projekt auf, außerhalb des Komponentenordners.

### Der Komponenten-Cache

Studio liest die Komponenten beim Start ein und hält sie in einem Cache. Nach einer Änderung an einer Komponente gilt:

- **Deskriptor oder Messages geändert:** Studio muss die Komponenten neu laden. Starten Sie Studio neu oder verwenden Sie die Neuladen-Funktion Ihrer Studio-Version (in vielen Versionen *Strg+Umschalt+F3*).
- **Templates geändert:** Studio muss die Templates neu übersetzen. Das geschieht beim Neuladen, aber die übersetzten Klassen werden zusätzlich im Workspace zwischengespeichert (siehe [6.2](06-template-to-job-code.md#62-schritt-1-templates-werden-zu-translator-klassen)). Verwendet Studio weiterhin alten Code, löschen Sie bei geschlossenem Studio den Ordner `.JETEmitters` im Workspace.

---

Zurück: [2. JET](02-jet-code-generator.md) · Weiter: [4. Die Code-Teile](04-code-parts.md)
