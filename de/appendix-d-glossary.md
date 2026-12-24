# Anhang D: Glossar

| Begriff | Bedeutung |
|---|---|
| **begin, main, end, finally** | Die Code-Teile einer Komponente: vor der ersten Zeile, pro Zeile, nach der letzten Zeile und im `finally`-Block des Subjobs ([Kapitel 4](04-code-parts.md)) |
| **cid** | Eindeutiger Name einer Komponenteninstanz in einem Job, z. B. `tReplaceNull_1`; `node.getUniqueName()`. Wird als Präfix oder Suffix für alle generierten Namen verwendet |
| **Code-Generator** | Der Teil von Studio, der aus einem Job-Design Java-Quellcode erzeugt (`CodeGenerator`) |
| **Deskriptor** | Die Datei `<name>_java.xml` |
| **ECodePart** | Enum der Code-Teile: `BEGIN`, `MAIN`, `END`, `FINALLY`, dazu interne wie `PROCESS_DATA_BEGIN` |
| **EConnectionType** | Enum der Verbindungstypen in der API: `FLOW_MAIN`, `ITERATE`, `ON_SUBJOB_OK` … |
| **Emitter** | Ältere Bezeichnung für eine Translator-Klasse (aus EMF: „Java Emitter Templates“) |
| **Familie** | Ordner einer Komponente in der Palette; bestimmt auch das Paket ihrer Translatoren |
| **Framework-Templates** | Studios eigene JET-Templates (`header.javajet`, `subprocess_header.javajet` …), die den Code um die Komponenten herum erzeugen ([6.4](06-template-to-job-code.md#64-framework-templates)) |
| **Generierungszeit** | Der Moment, in dem Studio den Quellcode des Jobs erzeugt; dann läuft der Code innerhalb von `<% %>` |
| **globalMap** | `Map<String, Object>`, die der ganze Job zur Laufzeit gemeinsam nutzt; trägt Rückgabewerte und gemeinsam genutzte Objekte |
| **IMPORTS** | Die Liste der Bibliotheken im Deskriptor, die der generierte Code braucht |
| **JET** | Java Emitter Templates, die Template-Engine aus dem Eclipse Modeling Framework |
| **`.javajet`** | Dateiendung der JET-Templates von Talend |
| **`.JETEmitters`** | Verstecktes Projekt im Studio-Workspace, das die Translator-Klassen zwischenspeichert |
| **Knoten (node)** | Eine Komponenteninstanz in einem Job, aus Sicht der Templates (`INode`) |
| **Komponente** | Ein Ordner mit Deskriptor, Templates, Messages, Icon und Bibliotheken, den Studio in der Palette anbietet |
| **Kontext** | Die Menge der Kontextvariablen eines Jobs, zur Laufzeit als `context.<name>` verfügbar |
| **Konnektor** | Eine Art von Verbindung, die eine Komponente annimmt oder anbietet, deklariert unter `CONNECTORS` ([Kapitel 5](05-connectors.md)) |
| **Laufzeit** | Der Moment, in dem der Job läuft |
| **Ordner für Benutzerkomponenten** | Der Ordner, aus dem Studio eigene Komponenten lädt (user component folder) |
| **resourceMap** | Eine Map, die nur in einer Subjob-Methode gilt, für Objekte, die der finally-Teil braucht |
| **Rückgabewert** | Ein Wert, den eine Komponente in der `globalMap` als `<cid>_<NAME>` veröffentlicht, deklariert unter `RETURNS` |
| **Row-Struct** | Die generierte Klasse `<Verbindung>Struct`, die eine Zeile einer Verbindung hält |
| **Schema** | Die Spaltendefinition einer Komponente oder Verbindung (`IMetadataTable`) |
| **Subjob** | Eine Gruppe von Komponenten, die über Row- und Iterate-Verbindungen verbunden sind; eine Java-Methode in der Job-Klasse |
| **Subtree** | Das Modell des Code-Generators für einen Subjob (`NodesSubTree`) |
| **Translator** | Die aus einem Template erzeugte Java-Klasse mit einer Methode `generate()`; Paket `org.talend.designer.codegen.translators.<familie>` |
| **Trigger** | Eine Verbindung ohne Daten, die entscheidet, wann ein anderer Subjob läuft: OnSubjobOk, OnComponentOk, RunIf … |

---

Zurück zum [Inhalt](README.md)
