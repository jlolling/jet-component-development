# Anhang A: Referenz des Deskriptor-XML

Referenz der Elemente und Attribute von `<name>_java.xml`, die in diesem Leitfaden vorkommen. Das Deskriptorformat kennt weitere Elemente (meist für spezielle Studio-Komponenten); die hier aufgeführten decken ab, was eigene Komponenten normalerweise brauchen.

## Gesamtstruktur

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

| Attribut | Werte | Bedeutung |
|---|---|---|
| `VERSION` | Text | Version der Komponente. Wird vom Maven-Plugin aus der Projektversion gesetzt. |
| `RELEASE_DATE` | `yyyyMMdd` | Release-Datum. Wird vom Maven-Plugin gesetzt. |
| `STATUS` | z. B. `ALPHA`, `BETA`, `RELEASE` | Nur informativ |
| `AUTHOR` | Text | Nur informativ |
| `STARTABLE` | `true`/`false` | Kann einen Subjob starten |
| `HAS_CONDITIONAL_OUTPUTS` | `true`/`false` | Nicht jeder Ausgang wird für jede Zeile gefüllt; Studio schließt Zweige in `if (rowX != null)` ein |
| `SCHEMA_AUTO_PROPAGATE` | `true`/`false` | Eingangsschema beim Verbinden in den Ausgang kopieren |
| `DATA_AUTO_PROPAGATE` | `true`/`false` | Werte gleichnamiger Spalten automatisch kopieren |
| `COMPATIBILITY` | `ALL` … | Betriebssysteme |
| `PLATEFORM` | `ALL` … | (Bei Talend so geschrieben) |
| `SERIAL` | Text | Ungenutzt, darf leer sein |

`HEADER` enthält ein (leeres) Element `<SIGNATURE/>`.

## FAMILIES

```xml
<FAMILIES>
  <FAMILY>Databases/PostgreSQL</FAMILY>
  <FAMILY>ELT</FAMILY>
</FAMILIES>
```

Ein oder mehrere Ordner in der Palette; Unterordner werden mit `/` getrennt. Die erste Familie bestimmt das Paket der Translator-Klassen.

## DOCUMENTATION

```xml
<DOCUMENTATION>
  <URL>https://github.com/jlolling/talendcomp_tReplaceNull</URL>
</DOCUMENTATION>
```

## CONNECTORS / CONNECTOR

| Attribut | Bedeutung |
|---|---|
| `CTYPE` | Typ: `FLOW`, `LOOKUP`, `MERGE`, `ITERATE`, `SUBJOB_OK`, `SUBJOB_ERROR`, `COMPONENT_OK`, `COMPONENT_ERROR`, `RUN_IF`, `TABLE`, `TABLE_REF`, `ROWS_END` |
| `NAME` | Name eines zusätzlichen Konnektors desselben Typs, z. B. `REJECT`, `FILTER` |
| `MIN_INPUT`, `MAX_INPUT` | Anzahl erlaubter eingehender Verbindungen; kein Attribut = keine Begrenzung; `0` = nicht erlaubt |
| `MIN_OUTPUT`, `MAX_OUTPUT` | Anzahl erlaubter ausgehender Verbindungen |
| `LINE_STYLE` | Linienart der Verbindung (`2` = gestrichelt) |
| `COLOR` | Farbe als RGB-Hexwert, z. B. `FF0000` |
| `BASE_SCHEMA` | Der Konnektor übernimmt sein Schema vom hier genannten Konnektor |

Siehe Kapitel [5](05-connectors.md).

## PARAMETERS, ADVANCED_PARAMETERS / PARAMETER

| Attribut | Bedeutung |
|---|---|
| `NAME` | Schlüssel des Parameters. In Templates `__NAME__`, in Messages `NAME.NAME` |
| `FIELD` | Art des Eingabeelements, siehe unten |
| `NUM_ROW` | Zeile im Einstellungsreiter; gleiche Zeile = nebeneinander |
| `REQUIRED` | `true`: Studio markiert die Komponente, wenn das Feld leer ist |
| `GROUP` | Name einer Gruppe; die Gruppenbeschriftung kommt aus `<GROUP>.NAME` in den Messages |
| `SHOW_IF`, `NOT_SHOW_IF` | Bedingung auf andere Parameter, z. B. `(READ_FROM_FILE == 'true') and (MODE == 'FAST')` |
| `READONLY` | `true`: angezeigt, aber nicht bearbeitbar |
| `NB_LINES` | Höhe von Tabellen und Memo-Feldern |
| `COLOR` | Textfarbe eines `LABEL` (`r;g;b`) |
| `FILTER` | Für `COMPONENT_LIST`: welche Komponententypen angeboten werden |

### Kindelemente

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

- `DEFAULT`: Vorgabewert. Ein `DEFAULT`-Element kann eine `IF`-Bedingung tragen; es gilt das erste passende.
- `ITEMS` / `ITEM`: Einträge einer `CLOSED_LIST` oder Spalten einer `TABLE`. `ITEMS DEFAULT` nennt den Vorgabeeintrag einer Liste. Bei einer Tabelle erzeugt `BASED_ON_SCHEMA="true"` eine Zeile pro Schemaspalte; jedes `ITEM` ist eine Spalte mit eigenem `FIELD` (`CHECK`, `TEXT`, `CLOSED_LIST` …) und optionalem `VALUE` als Vorgabe.

### Feldtypen

| FIELD | Eingabeelement | Wert über `ElementParameterParser` |
|---|---|---|
| `TEXT` | Einzeiliger Text | Java-Ausdruck, wie eingegeben |
| `MEMO`, `MEMO_JAVA`, `MEMO_SQL` | Mehrzeiliger Text, mit Syntaxhervorhebung für Java/SQL | Java-Ausdruck, wie eingegeben |
| `PASSWORD` | Verdeckter Text | Java-Ausdruck (in der Job-Datei verschlüsselt) |
| `FILE`, `DIRECTORY` | Text mit Datei-/Ordnerauswahl | Java-Ausdruck |
| `CHECK` | Checkbox | `"true"` / `"false"` |
| `CLOSED_LIST` | Auswahlliste | `VALUE` des gewählten Eintrags |
| `OPENED_LIST` | Auswahlliste, die auch freien Text annimmt | Der Wert |
| `COMPONENT_LIST` | Auswahlliste der Komponenten im Job | Eindeutiger Name der gewählten Komponente |
| `COLUMN_LIST`, `PREV_COLUMN_LIST` | Auswahlliste der Spalten der eigenen / vorherigen Komponente | Spaltenname |
| `TABLE` | Tabelle | `List<Map<String, String>>` über `getObjectValue` |
| `SCHEMA_TYPE` | Schema-Editor | Über `node.getMetadataList()` |
| `ENCODING_TYPE` | Auswahl der Zeichenkodierung | Java-Ausdruck |
| `LABEL` | Nur Text | – |

## CODEGENERATION / IMPORTS / IMPORT

```xml
<CODEGENERATION>
  <IMPORTS>
    <IMPORT NAME="poi" MODULE="poi-4.1.2.jar" MVN="mvn:org.apache.poi/poi/4.1.2" REQUIRED="true"/>
  </IMPORTS>
</CODEGENERATION>
```

| Attribut | Bedeutung |
|---|---|
| `NAME` | Name der Bibliothek |
| `MODULE` | Dateiname des Jars |
| `MVN` | Maven-Koordinaten, `mvn:groupId/artifactId/version` |
| `REQUIRED` | `true`: das Jar wird immer gebraucht |

Wird vom Maven-Plugin erzeugt (Kapitel [8.4](08-build-tests-maven.md#84-das-maven-plugin-für-komponenten)).

## RETURNS / RETURN

```xml
<RETURNS>
  <RETURN NAME="NB_LINE" TYPE="id_Integer" AVAILABILITY="AFTER"/>
  <RETURN NAME="STATEMENT_SQL" TYPE="id_String" AVAILABILITY="FLOW"/>
</RETURNS>
```

| Attribut | Bedeutung |
|---|---|
| `NAME` | Name; der `globalMap`-Schlüssel ist `<cid>_<NAME>` |
| `TYPE` | Talend-Typ: `id_String`, `id_Integer`, `id_Long`, `id_Boolean`, `id_Date`, `id_Object` … |
| `AVAILABILITY` | `AFTER`: gültig, nachdem die Komponente fertig ist; `FLOW`: gültig während Zeilen/Iterationen |

Die Beschriftung kommt aus `<NAME>.NAME` in den Messages. Das Template muss den Wert schreiben.

---

Zurück zum [Inhalt](README.md)
