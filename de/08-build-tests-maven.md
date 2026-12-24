# 8. Build-Prozess, Tests und Maven-Plugins

## 8.1 Warum Komponenten mit Maven bauen

Einen Komponentenordner kann man von Hand pflegen: Jars hineinkopieren, die `IMPORTS` schreiben, die Version im Deskriptor setzen. Das funktioniert für eine kleine Komponente und scheitert, sobald die Komponente wächst:

| Handarbeit | Typisches Problem |
|---|---|
| Bibliotheks-Jars in den Ordner kopieren | Alte Versionen bleiben liegen; transitive Abhängigkeiten werden vergessen |
| `IMPORTS` in `_java.xml` schreiben | Ein Jar liegt im Ordner, steht aber nicht in den `IMPORTS`: Der Job funktioniert in Studio und scheitert nach dem Export mit `NoClassDefFoundError` |
| `VERSION` und `RELEASE_DATE` setzen | Die Version in Studio passt nicht zum ausgelieferten Code |
| Messages prüfen | Eine fehlende Beschriftung erscheint als roher Schlüssel in der Studio-Oberfläche |
| Templates testen | Fehler zeigen sich erst in Studio, Job für Job |

Ein Maven-Build löst all das mit einem Befehl, jedes Mal.

## 8.2 Aufbau eines Komponentenprojekts

Ein Komponentenprojekt hat zwei Hälften, die nur über generierten Code verbunden sind:

```
talendcomp_tSQLScriptParser/
├── pom.xml
├── src/main/java/                     1. Java-Bibliothek (Laufzeitlogik)
│   └── de/jlo/talendcomp/dbtools/parser/SQLParser.java
├── src/test/java/                     Tests für Bibliothek und Templates
├── src/main/components/               2. Komponentendefinition (Quellen)
│   └── tSQLScriptParser/
│       ├── tSQLScriptParser_java.xml
│       ├── tSQLScriptParser_begin.javajet
│       ├── tSQLScriptParser_end.javajet
│       ├── tSQLScriptParser_messages.properties
│       └── tSQLScriptParser_icon32.png
└── target/components/                 fertige Komponente (vom Build geschrieben)
```

1. Die **Bibliothek** in `src/main/java` ist ein normales Maven-Jar. Der generierte Job-Code ruft ihre Klassen mit voll qualifiziertem Namen auf.
2. Die **Komponentendefinition** in `src/main/components/<Name>/` enthält Deskriptor, Templates, Messages und Icon, aber **keine Jars** und keine generierten `IMPORTS`: Diese fügt der Build hinzu.

Ein Projekt kann mehrere Komponenten enthalten, die sich eine Bibliothek teilen, zum Beispiel die JSON-Komponenten in [talendcomp_tJSONDoc](https://github.com/jlolling/talendcomp_tJSONDoc) (`tJSONDocOpen`, `tJSONDocInput`, `tJSONDocOutput`, `tJSONDocSave` …).

## 8.3 Der Maven-Lebenszyklus einer Komponente

```mermaid
flowchart LR
    C["compile<br/>Klassen der Bibliothek"] --> T["test<br/>Bibliothek + Templates"] --> P["package<br/>Projekt-Jar"] --> I["install<br/>Komponente zusammenstellen<br/>(Plugin-Goal 'component')"]
    I --> TC["target/components/&lt;Name&gt;"]
    I --> SF["Ordner für<br/>Benutzerkomponenten"]
```

| Phase | Beitrag |
|---|---|
| `compile` | Kompiliert die Bibliothek |
| `test` | Führt die Unit-Tests der Bibliothek und die Template-Tests aus (8.5, 8.6) |
| `package` | Baut das Projekt-Jar |
| `install` | Das Komponenten-Plugin stellt jede Komponente zusammen: kopiert die Quellen, fügt das Projekt-Jar und seine Abhängigkeiten hinzu, schreibt `IMPORTS`, Version und Release-Datum, prüft Messages und Templates und kopiert das Ergebnis in den Ordner für Benutzerkomponenten von Studio |

Befehle:

```bash
mvn clean install                  # vollständiger Build mit Tests und Zusammenstellung der Komponenten
mvn clean install -DskipTests      # ohne Tests
mvn test -Dtest=TestTemplates      # eine Testklasse
```

Seit Version 5.0 des Plugins ist die Zusammenstellung der Komponente an `install` gebunden. `mvn package` baut und testet das Jar, erzeugt aber keine Komponente.

## 8.4 Das Maven-Plugin für Komponenten

Das Plugin `cimt-talendcomp-maven-plugin` ([Quellen](https://github.com/jlolling/talendcomp_maven_plugins), auf Maven Central mit der groupId `de.cimt.talendcomp`) hat ein Goal, `component`. Jede Komponente des Projekts bekommt eine Execution:

```xml
<plugin>
    <groupId>de.cimt.talendcomp</groupId>
    <artifactId>cimt-talendcomp-maven-plugin</artifactId>
    <version>5.0</version>
    <configuration>
        <studioUserComponentFolder>${custom_component_folder}</studioUserComponentFolder>
        <useTalendLibrariesMavenLocation>false</useTalendLibrariesMavenLocation>
    </configuration>
    <executions>
        <execution>
            <id>tSQLScriptParser</id>
            <goals>
                <goal>component</goal>
            </goals>
            <configuration>
                <componentName>tSQLScriptParser</componentName>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Nur `componentName` ist Pflicht. Einstellungen für alle Executions gehören in die `configuration` des Plugins, Einstellungen für eine Komponente in ihre Execution. Die vollständige Parameterliste steht in Anhang [E](appendix-e-maven-plugin-reference.md).

Der Ordner für Benutzerkomponenten ist auf jedem Rechner anders. Definieren Sie ihn als Property in `~/.m2/settings.xml` statt in der `pom.xml`:

```xml
<settings>
  <profiles>
    <profile>
      <id>talend</id>
      <properties>
        <custom_component_folder>/path/to/talend_user_components</custom_component_folder>
      </properties>
    </profile>
  </profiles>
  <activeProfiles>
    <activeProfile>talend</activeProfile>
  </activeProfiles>
</settings>
```

### Was das Plugin Schritt für Schritt tut

**1. Quellen kopieren.** `src/main/components/<Name>` wird nach `target/components/<Name>` kopiert. Alles Weitere arbeitet auf der Kopie; die Quellen werden nie verändert.

**2. Bibliotheken sammeln.** Das Projekt-Jar und alle seine Abhängigkeiten werden in den Komponentenordner kopiert; Jars eines früheren Builds werden vorher entfernt.

- Abhängigkeiten mit den Scopes in `excludeScopes` (Vorgabe `system,test,provided`) werden weggelassen. Abhängigkeiten mit `compile` und `runtime` werden aufgenommen; Bibliotheken brauchen ihre Laufzeitabhängigkeiten oft im Job.
- Verwenden Sie den Scope `provided` für Bibliotheken, die die Job-Laufzeit bereits mitbringt (zum Beispiel `log4j-api`), damit die Komponente keine zweite Kopie mitliefert.
- Verwenden Sie den Scope `test` für Testbibliotheken wie JUnit und `mock-talend-javajet`.
- `noJars=true` fügt überhaupt keine Jars und keine `IMPORTS` hinzu. Das ist nützlich, wenn sich mehrere Komponenten eine Bibliothek teilen und eine von ihnen sie mitbringt.
- `jarExcludePattern` (ein regulärer Ausdruck) lässt einzelne Jars für eine Komponente weg.

**3. Die `IMPORTS` schreiben.** Für jedes Jar schreibt das Plugin ein `IMPORT`-Element mit seinen Maven-Koordinaten:

```xml
<IMPORT NAME="poi" MODULE="poi-4.1.2.jar" MVN="mvn:org.apache.poi/poi/4.1.2" REQUIRED="true"/>
```

Mit `useTalendLibrariesMavenLocation=false` sind die Koordinaten die echten Maven-Koordinaten des Jars. Die Vorgabe (`true`) legt alle Jars unter der künstlichen groupId `org.talend.libraries` ab, die ältere Studio-Versionen erwarteten. Seit Talend 8 funktionieren die echten Koordinaten und sind die bessere Wahl.

**4. Version und Release-Datum setzen.** `VERSION` im `HEADER` wird auf die Projektversion gesetzt, `RELEASE_DATE` auf das Build-Datum (oder auf `componentReleaseDate`). Mit `addReleaseLabel=true` (Vorgabe) fügt das Plugin den erweiterten Einstellungen außerdem eine Beschriftung mit Version und Build-Datum hinzu, damit Anwender sehen, welchen Build sie haben:

```xml
<PARAMETER NAME="RELEASE_LABEL_20170127" FIELD="LABEL" COLOR="0;0;0" NUM_ROW="900">
  <DEFAULT>Release: 1.2 build at: 20170127</DEFAULT>
</PARAMETER>
```

Die Projektversion in der `pom.xml` ist damit die **einzige** Stelle, an der die Version gepflegt wird.

**5. Messages prüfen.** Mit `checkMessageProperties=true` (Vorgabe) schlägt der Build fehl, wenn ein Parameter, eine Tabellenspalte oder ein Rückgabewert keine Beschriftung in `_messages.properties` hat oder `LONG_NAME` fehlt.

**6. Templates prüfen.** Mit `checkJetFiles=true` (Vorgabe) prüft das Plugin, ob `<%` und `%>` in jedem Template ausgeglichen sind.

**7. In Studio kopieren.** Die fertige Komponente wird nach `studioUserComponentFolder` kopiert. Nach dem Neuladen der Komponenten verwendet Studio den neuen Build.

> Bearbeiten Sie niemals Dateien in `target/components` oder im Ordner für Benutzerkomponenten. Der nächste Build überschreibt sie. Ändern Sie die Quellen in `src/main/components`.

## 8.5 Test der Java-Bibliothek

Die Bibliothek ist gewöhnliches Java und wird wie jede andere Bibliothek getestet, mit JUnit, ohne Studio:

```java
// aus talendcomp_tSQLScriptParser, src/test/java/.../TestParseSQL.java (gekürzt)
public class TestParseSQL {

    @Test
    public void testFindWithNames() throws Exception {
        String sql1 = "with ws1 as (\n"
                    + "    select schema_c.function1(x) as alias_x from schema_c.table_c\n"
                    + "), \n"
                    + "ws2 AS(\n"
                    + "    select y from schema_d.table_d\n"
                    + "),ws3 as (select y from schema_d.table_d)\n"
                    + "select ... from schema_a.table_1 ta \n"
                    + "join schema_b.table_b tb using(c) \n"
                    + "join ws1 using(c)";
        SQLParser parser = new SQLParser();
        List<String> tableList = parser.findWithNames(sql1);
        assertEquals(3, tableList.size());
    }

}
```

Hier sollte der Großteil der Tests stattfinden; ein weiterer Grund, die Logik in der Bibliothek zu halten (siehe [7.1](07-best-practices.md#71-generator-klein-halten-logik-in-eine-bibliothek-verlagern)).

Externe Systeme (Datenbanken, Webservices) werden in Tests durch Test-Doubles oder lokale Testinstanzen ersetzt. Halten Sie Tests, die ein echtes System brauchen, in einer eigenen Klasse oder einem eigenen Maven-Profil, damit der normale Build überall läuft.

## 8.6 Test der JET-Templates ohne Studio

### Das Problem

Template-Fehler zeigen sich normalerweise erst in Studio: nachdem die Komponente gebaut, Studio neu geladen, ein Job geöffnet und generiert wurde. Jeder Fehler kostet einen kompletten Durchlauf. Manche Fehler treten nur bei einer bestimmten Kombination von Einstellungen auf, und niemand probiert alle von Hand aus.

### mock-talend-javajet

Die Testbibliothek `mock-talend-javajet` ([Quellen](https://github.com/jlolling/mock-talend-javajet), groupId `io.github.jlolling` auf Maven Central) übersetzt, kompiliert und führt die Templates in einem Unit-Test aus:

```xml
<dependency>
    <groupId>io.github.jlolling</groupId>
    <artifactId>mock-talend-javajet</artifactId>
    <version>1.1</version>
    <scope>test</scope>
</dependency>
```

Sie enthält:

- **Stubs der Code-Generierungs-API** unter ihren originalen Paketnamen (`INode`, `ElementParameterParser`, `IConnection`, `IMetadataTable`, `CodeGeneratorArgument` …), mit den Membern, die Komponenten-Templates verwenden,
- **Fake-Implementierungen** von Knoten, Verbindungen, Schemas und dem Job (`FakeNode`, `FakeConnection`, `FakeMetadataTable`, `FakeProcess`); ein aus dem Deskriptor erzeugter Knoten hat jeden Parameter auf seinem Vorgabewert,
- **einen JET-Übersetzer und einen In-Memory-Compiler** (`JetTemplate`, `JetComponent`).

Fehler werden mit Template-Datei und Zeile gemeldet, zum Beispiel `tMyComp_begin.javajet:42: cannot find symbol`. Die Tests brauchen ein JDK (die Templates werden mit `javax.tools` kompiliert). Mit Scope `test` landet die Bibliothek nicht in der Komponente.

### Stufe 1: Alle Templates kompilieren mit Vorgabewerten

Ein Test für das ganze Projekt findet die meisten Fehler im Generator-Code:

```java
public class TestTemplates {

    private static Map<String, JetComponent> components;

    @BeforeClass
    public static void loadComponents() {
        components = JetComponent.loadAll(Paths.get("src/main/components"));
    }

    @Test
    public void testGenerateWithDefaults() {
        List<String> errors = new ArrayList<>();
        for (JetComponent component : components.values()) {
            for (String phase : component.getPhases()) {
                try {
                    component.generate(phase, component.createNode(component.getComponentName() + "_1"));
                } catch (JetTemplateException e) {
                    errors.add(component.getComponentName() + " " + phase + ": " + e.getMessage());
                }
            }
        }
        assertTrue(String.join("\n", errors), errors.isEmpty());
    }

}
```

### Stufe 2: Den Code für eine konkrete Job-Konfiguration generieren

Ein Test kann einen kleinen Job um die Komponente herum aufbauen und den generierten Code prüfen. Die Werte werden so gesetzt, wie Studio sie liefern würde (siehe die Tabelle in [2.4](02-jet-code-generator.md#24-der-blick-des-generators-auf-den-job)):

```java
JetComponent comp = JetComponent.load(Paths.get("src/main/components/tJSONDocOutput"));

FakeProcess job = new FakeProcess("testjob");
FakeNode input = job.addNode(new FakeNode("tFixedFlowInput_1", "tFixedFlowInput"));
input.setSchema(new FakeMetadataTable("tFixedFlowInput_1")
        .addColumn("id", "id_Integer", false)
        .addColumn("name", "id_String"));

FakeNode node = job.addNode(comp.createNode("tJSONDocOutput_1"));  // alle Parameter auf Vorgabewerten
node.setSchema(((FakeMetadataTable) input.getMetadataList().get(0)).copy("tJSONDocOutput_1"));
node.setParam("JSON_DOCUMENT", "tJSONDocOpen_1");                  // COMPONENT_LIST: eindeutiger Name
node.setParam("PARENT_JSON_PATH", "\"$.items\"");                   // TEXT: Java-Ausdruck, mit Anführungszeichen
node.setParam("DIE_IF_PARENT_NOT_EXISTS", true);                    // CHECK
FakeConnection.connect(input, node, "row1");

String begin = comp.generate(JetComponent.BEGIN, node);
String main = comp.generate(JetComponent.MAIN, node);
String end = comp.generate(JetComponent.END, node);

assertTrue(main.contains("row1.name"));
```

Einstellungen, die sich in Studio nur mühsam ausprobieren lassen (alle Optionen einer `CLOSED_LIST`, leere Schemas, fehlende Verbindungen), lassen sich in einer Schleife testen.

### Stufe 3: Den generierten Code kompilieren und ausführen

Die generierten Teile lassen sich auch kompilieren und ausführen. Den Rahmen (eine Methode pro Subjob, `globalMap`, die `rowXStruct`-Klassen, die Schleife um `main`) stellt normalerweise Studio bereit; der Test muss ihn selbst liefern.

Das Projekt [talendcomp_tSQLScriptParser](https://github.com/jlolling/talendcomp_tSQLScriptParser) tut das in `TestTemplatesGenerated`. Der Test generiert die begin- und end-Teile von `tSQLScriptParser` für einen Knoten mit den zu prüfenden Einstellungen, setzt sie zusammen mit einem Platzhalter für den iterierten Subjob in eine kleine Klasse, kompiliert diese mit `JavaSourceCompiler` und führt sie aus:

```java
private static ParserJob createJob(Object... params) throws Exception {
    FakeProcess process = new FakeProcess("script_job");
    FakeNode node = process.addNode(component.createNode("tSQLScriptParser_1"));
    for (int i = 0; i < params.length; i += 2) {
        node.setParam((String) params[i], params[i + 1]);
    }
    String className = "ParserJob" + System.nanoTime();
    String cid = "tSQLScriptParser_1";
    StringBuilder src = new StringBuilder();
    src.append("package jobgen;\n");
    src.append("public class ").append(className).append(" implements ").append(ParserJob.class.getCanonicalName()).append(" {\n");
    src.append("public final java.util.Map<String, Object> globalMap = new java.util.HashMap<>();\n");
    src.append("public java.util.Map<String, Object> getGlobalMap() { return globalMap; }\n");
    src.append("public java.util.List<Object[]> run() throws Exception {\n");
    src.append("java.util.List<Object[]> result = new java.util.ArrayList<>();\n");
    src.append(component.generate(JetComponent.BEGIN, node));
    // the iterated subjob
    src.append("result.add(new Object[] {globalMap.get(\"" + cid + "_STATEMENT_INDEX\"), globalMap.get(\"" + cid
            + "_STATEMENT_SQL\"), globalMap.get(\"" + cid + "_STATEMENT_TYPE\"), globalMap.get(\"" + cid + "_STATEMENT_COUNT\")});\n");
    src.append(component.generate(JetComponent.END, node));
    src.append("return result;\n");
    src.append("}\n");
    src.append("}\n");
    Class<?> jobClass = new JavaSourceCompiler().compile("jobgen." + className, src.toString());
    return (ParserJob) jobClass.getDeclaredConstructor().newInstance();
}

@Test
public void testRemoveComments() throws Exception {
    String script = "\"select /*+ parallel(4) */ a from t;\"";
    assertEquals("select /*+ parallel(4) */ a from t", createJob("SQL_SCRIPT", script).run().get(0)[1]);
    assertEquals("select  a from t", createJob("SQL_SCRIPT", script, "REMOVE_COMMENTS", true).run().get(0)[1]);
}
```

Die mit „the iterated subjob“ markierte Zeile steht für alles, was Studio in die Schleife setzen würde (siehe [5.3](05-connectors.md#53-iterate)). Sie zeichnet die `globalMap`-Werte jeder Iteration auf, sodass der Test die Rückgabewerte so prüfen kann, wie eine iterierte Komponente sie sehen würde.

Diese Stufe lohnt sich für Komponenten, deren generierter Code echte Logik enthält oder eine Schleifenstruktur über mehrere Teile hinweg.

### Strikte Knoten: Parameter finden, die es nicht gibt

Ein aus dem Deskriptor erzeugter Knoten ist **strikt**: Das Lesen eines Parameters, den `_java.xml` nicht deklariert, wirft eine Exception. In Studio liefert ein solcher Zugriff kommentarlos `null`, was Tippfehler (`"__DIE_ON_EROR__"`) und Parameter verdeckt, die aus dem Deskriptor entfernt, aber in einem Template noch gelesen werden.

### Grenzen

- Die Stubs decken ab, was Komponenten-Templates typischerweise verwenden. Ein Template, das eine andere Talend-Methode aufruft, kompiliert erst, wenn die Methode im Stub ergänzt wurde.
- `<%@ include %>` wird nicht unterstützt.
- Der Test ersetzt keine abschließende Prüfung in Studio (siehe 8.7).

## 8.7 Test in Studio

Automatische Tests prüfen die Templates; ein Test in Studio prüft das Zusammenspiel:

- Halten Sie für jede Komponente einen Satz **Testjobs** vor: einen pro wichtiger Funktion und Konnektor-Kombination (in einem Flow, iteriert, mit OnComponentOk, mit Reject-Ausgang, in einer parallelen Iteration).
- Laden Sie nach jedem Build die Komponenten neu und **schauen Sie sich den generierten Code** der Testjobs an (Reiter *Code*), besonders nach Änderungen an der begin/end-Struktur.
- **Führen Sie** die Testjobs aus, und **bauen und starten Sie** mindestens einmal den exportierten Job außerhalb von Studio. Dabei fallen fehlende `IMPORTS` auf.
- Testen Sie mit Talend Studio **und** Talaxie, wenn Sie beide unterstützen.

## 8.8 Versionierung, Release und Verteilung

- **Eine Version**, gepflegt in der `pom.xml`. Das Plugin schreibt sie in den Deskriptor.
- Erhöhen Sie die Version bei jedem Release, das Anwender erhalten. Studio zeigt sie in den erweiterten Einstellungen (Release-Beschriftung) und im Tooltip der Komponente an, was Supportfragen leicht beantwortbar macht.
- **Verteilen** Sie den fertigen Komponentenordner `target/components/<Name>` als Zip-Datei, zum Beispiel als GitHub-Release. Anwender entpacken ihn in ihren Ordner für Benutzerkomponenten.
- Bibliotheken, die auch andere Projekte nutzen können, lassen sich auf Maven Central veröffentlichen; Komponenten selbst sind keine Maven-Artefakte.

## 8.9 Checkliste vor einem Release

- [ ] `mvn clean install` läuft fehlerfrei, einschließlich:
  - [ ] Unit-Tests der Bibliothek
  - [ ] Template-Tests (mindestens Stufe 1)
  - [ ] Messages- und JET-Prüfung des Plugins
- [ ] Version in der `pom.xml` erhöht
- [ ] Testjobs in Studio generiert und ausgeführt
- [ ] Ein Testjob exportiert, gebaut und außerhalb von Studio ausgeführt
- [ ] Dokumentation aktualisiert (Parameter, Rückgabewerte, Änderungen)
- [ ] Release aus `target/components/<Name>` erstellt

---

Zurück: [7. Bewährte Vorgehensweisen](07-best-practices.md) · Weiter: [Anhang A: Referenz des Deskriptor-XML](appendix-a-descriptor-reference.md)
