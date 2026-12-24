# 1. Einführung

## 1.1 Zweck und Zielgruppe

Dieser Leitfaden erklärt, wie eigene Komponenten für Talend Studio (Talend Open Studio, Talend 8) und Talaxie aufgebaut sind. Er richtet sich an Java-Entwickler, die Talend-Jobs bereits nutzen und nun eigene Komponenten schreiben möchten.

Nach der Lektüre sollten Sie:

- JET-Templates lesen und schreiben können,
- erklären können, welchen Code eine Komponente zu einem Job beiträgt und wo dieser Code landet,
- die passenden Konnektoren für eine Komponente wählen können,
- eine Komponente von ihren Template-Dateien bis zur Java-Klasse eines Jobs verfolgen können,
- Komponenten mit Maven bauen, testen und ausliefern können.

## 1.2 Was eine eigene Komponente ist

Ein Talend-Job ist ein Java-Programm. Studio interpretiert den Job nicht zur Laufzeit, sondern **erzeugt Java-Quellcode** aus dem Job-Design, kompiliert ihn und führt ihn aus. Jede Komponente im Job steuert Teile dieses Java-Codes bei.

Eine eigene Komponente ist deshalb kein Plugin, das in Studio läuft. Sie besteht aus **Code-Templates** und einem **Deskriptor**, der Studio mitteilt, welche Einstellungen die Komponente hat und wie sie verbunden werden darf. Wenn ein Job generiert wird, führt Studio die Templates aus und fügt ihre Ausgabe in die Job-Klasse ein.

```mermaid
flowchart LR
    A[Job-Design in Studio] --> B[Code-Generator]
    C[Templates der Komponente<br/>begin / main / end / finally] --> B
    B --> D[Job-Klasse .java]
    D --> E[Compiler]
    E --> F[Lauffähiger Job]
```

### Wann eine Komponente die richtige Wahl ist

| Situation | Bessere Wahl |
|---|---|
| Ein paar Zeilen Java, einmal in einem Job verwendet | `tJava`, `tJavaRow`, `tJavaFlex` |
| Eine Hilfsfunktion für Ausdrücke in vielen Jobs | Eine Routine |
| Logik mit Einstellungen in der Oberfläche, einem Schema, Konnektoren und Bibliotheken, die in vielen Jobs oder von anderen Personen genutzt wird | **Eine eigene Komponente** |
| Zugriff auf ein System oder Dateiformat, das Talend nicht unterstützt | **Eine eigene Komponente** |

Eine Komponente bietet den Anwendern eine klare Oberfläche, verbirgt die technischen Details, bringt ihre Bibliotheken mit und wird einmal getestet statt in jedem Job.

## 1.3 Beispiele in diesem Leitfaden

Der Leitfaden verwendet echte Komponenten und echte Jobs statt ausgedachter Beispiele. Die Quellen der Komponenten sind öffentlich, und die Jobs können heruntergeladen und in Studio importiert werden (siehe [Import der Beispieljobs](#import-der-beispieljobs)). Der gezeigte generierte Code wurde vom Code-Generator von Studio für diese Jobs erzeugt; in Ihrem Studio ist der Code bis auf Details wie Zeilennummern derselbe.

**Komponenten**

- **`tReplaceNull`** ist das durchgehende Hauptbeispiel. Die Komponente sitzt in einem Datenfluss und ersetzt `null`-Werte durch Vorgabewerte. Sie hat einen begin-, einen main- und einen end-Teil, ein Schema, einen Tabellen-Parameter und einen Rückgabewert und ist klein genug, um sie vollständig zu lesen.
- **`tSQLScriptParser`** zerlegt ein SQL-Skript in einzelne Anweisungen und iteriert über sie. Die Komponente zeigt, wie eine Schleife im begin-Teil geöffnet und im end-Teil geschlossen wird, mit einem `ITERATE`-Konnektor.
- **`tJSONDocInputStream`** zeigt eine Komponente, die in ihrem finally-Teil eine Datei freigibt.

**Jobs**

| Job | Komponenten und Verbindungen | Verwendet für |
|---|---|---|
| `test_tReplaceNull` | `tFixedFlowInput_1` → `row1` → `tSchemaComplianceCheck_1` → `row3` → `tReplaceNull_1` → `row2` → `tLogRow_1` | Code-Teile, Verschachtelung eines Flows (Kapitel 4, 6) |
| `sqlscript_parser_scenario` | `tSQLScriptParser_1` → Iterate → `tJava_1` → zwei RunIf-Verbindungen → `tPostgresqlRow_1` / `tPostgresqlInput_1` → `row1` → `tLogRow_1` | Iterate und RunIf (Kapitel 5) |
| `test_tPostgresqlTableTransfer_parallel` | `tLoop_1` → Iterate → `tPostgresqlConnection_2` → OnComponentOk → `tPostgresqlConnection_3` → OnSubjobOk → `tPostgresqlTableTransfer_1` | OnComponentOk (Kapitel 5) |
| `test_tJSONDocOutput_null_empty` | `tJSONDocOpen_1` → OnSubjobOk → `tFixedFlowInput_1` → `row1` → `tJSONDocOutput_1`; `tFixedFlowInput_1` → OnSubjobOk → `tJSONDocSave_1` | OnSubjobOk, Aufbau der Job-Klasse (Kapitel 5, 6) |

### Import der Beispieljobs

Die vier Jobs stehen als Archiv bereit: [examples/jet-doc-example-jobs.zip](../examples/jet-doc-example-jobs.zip).

1. Installieren Sie die Komponenten, die die Jobs verwenden, in Ihren Ordner für Benutzerkomponenten: `tReplaceNull`, `tSQLScriptParser`, die tJSONDoc-Komponenten und `tPostgresqlTableTransfer` (aus [talendcomp_tDBTableTransfer](https://github.com/jlolling/talendcomp_tDBTableTransfer)). Laden Sie die Komponenten neu.
2. Klicken Sie in Studio im Repository mit der rechten Maustaste auf *Job Designs* und wählen Sie *Import items*.
3. Wählen Sie *Select archive file*, dann `jet-doc-example-jobs.zip`, markieren Sie alle Elemente und klicken Sie auf *Finish*.

Die Jobs erscheinen im Ordner `jet_doc_examples`. Passwörter und Verbindungsdaten wurden aus den Datenbank-Jobs entfernt; diese Jobs müssen nur **generiert**, nicht ausgeführt werden, denn Kapitel 5 betrachtet ihren Code. Den generierten Code sehen Sie, wenn Sie einen Job öffnen und auf den Reiter *Code* wechseln.

![Job test_tReplaceNull](../images/job_test_tReplaceNull.png)

*Job `test_tReplaceNull`*

![Job sqlscript_parser_scenario](../images/job_sqlscript_parser_scenario.png)

*Job `sqlscript_parser_scenario`*

![Job test_tPostgresqlTableTransfer_parallel](../images/job_test_tPostgresqlTableTransfer_parallel.png)

*Job `test_tPostgresqlTableTransfer_parallel` (die Verbindungskomponenten tragen die Beschriftungen „source“ und „target“)*

![Job test_tJSONDocOutput_null_empty](../images/job_test_tJSONDocOutput_null_empty.png)

*Job `test_tJSONDocOutput_null_empty`*

### Wichtige Einstellungen der Beispieljobs

Falls Sie das Archiv nicht importieren können oder die Jobs selbst nachbauen möchten: Dies sind die Einstellungen, auf die es bei den Beispielen ankommt. Alles andere bleibt auf dem Vorgabewert.

**`test_tReplaceNull`**

- `tFixedFlowInput_1`: Schema mit den Spalten `boolean_value` (Boolean), `string_value` (String), `date_value` (Date, Muster `"dd-MM-yyyy"`), `integer_value` (Integer), `double_value` (Double), `float_value` (Float), `short_value` (Short), `long_value` (Long), `bigdecimal_value` (BigDecimal), `int_value` (Integer, **nicht nullable**), `key_col` (String, **Schlüssel**), `doc_value` (Document), `object_value` (Object). *Use Inline Table* mit vier Zeilen, in denen die meisten Werte leer (`null`) bleiben.
- `tSchemaComplianceCheck_1`: *Check all columns from schema*.
- `tReplaceNull_1`: *Ignore null value in key columns* aktiviert; in der Tabelle *Columns* der Ersatzwert `"--"` für `string_value`.
- `tLogRow_1`: Modus *Table*.

**`sqlscript_parser_scenario`**

- `tSQLScriptParser_1`: SQL-Skript `"update mytable set somefield=1; call my_procedure();"`.
- `tJava_1`: kein Code.
- RunIf zu `tPostgresqlRow_1`: `"query".equals(((String)globalMap.get("tSQLScriptParser_1_STATEMENT_TYPE"))) == false`.
- RunIf zu `tPostgresqlInput_1`: `"query".equals(((String)globalMap.get("tSQLScriptParser_1_STATEMENT_TYPE")))`, Abfrage `((String)globalMap.get("tSQLScriptParser_1_STATEMENT_SQL"))`, gefolgt von einem `tLogRow_1`.

**`test_tPostgresqlTableTransfer_parallel`**

- `tLoop_1`: *For*-Schleife von 1 bis 10.
- Iterate-Verbindung zu `tPostgresqlConnection_2`: *Enable parallel execution* mit 8 Threads.
- `tPostgresqlConnection_2` und `tPostgresqlConnection_3`: beliebige PostgreSQL-Verbindungsdaten.
- `tPostgresqlTableTransfer_1` (Komponente aus dem Projekt [talendcomp_tDBTableTransfer](https://github.com/jlolling/talendcomp_tDBTableTransfer)): beliebige Quell- und Zieltabelle.

**`test_tJSONDocOutput_null_empty`**

- `tJSONDocOpen_1`: *Empty object*.
- `tFixedFlowInput_1`: Schema `null_value` (String), `empty_value` (String); *Use Single Table* mit den Werten `null` und `""`.
- `tJSONDocOutput_1`: JSON-Dokument von `tJSONDocOpen_1`, Parent-Pfad `"$"`, Ausgabestruktur *Single object*.
- `tJSONDocSave_1`: Ausgabe auf die Konsole, formatiert (pretty print).

## 1.4 Konventionen und Voraussetzungen

### Voraussetzungen

- Talend Studio 8 oder Talaxie, mit **Java 17**.
- Ein JDK 17 oder neuer und Maven 3 für den Build (Kapitel 8).
- Grundkenntnisse über Talend-Jobs: Subjobs, Row-Verbindungen, Trigger, Schemas, `globalMap`.

### Konventionen

- `tMyComponent` steht für den Namen einer beliebigen Komponente.
- `cid` ist der eindeutige Name einer Komponenteninstanz in einem Job, zum Beispiel `tReplaceNull_1` (siehe [4.8](04-code-parts.md#48-variablennamen-und-die-cid)).
- **Generierungszeit** bezeichnet den Moment, in dem Studio den Java-Code des Jobs erzeugt. **Laufzeit** bezeichnet den Moment, in dem der Job läuft.
- Codebeispiele sind gekürzt, wo nur ein Teil wichtig ist; `...` markiert ausgelassenen Code.

### Wo Studio eigene Komponenten sucht

Studio lädt eigene Komponenten aus dem **Ordner für Benutzerkomponenten** (user component folder), der in den Studio-Einstellungen festgelegt wird (*Talend → Components → User component folder*). Jede Komponente ist dort ein Unterordner, dessen Name der Name der Komponente ist.

---

Weiter: [2. JET: ein Template-basierter Java-Code-Generator](02-jet-code-generator.md)
