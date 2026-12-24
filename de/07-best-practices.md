# 7. Bewährte Vorgehensweisen und Muster

## 7.1 Generator klein halten, Logik in eine Bibliothek verlagern

Die wichtigste Regel: **Die Templates sollen Aufrufe generieren, keine Algorithmen.** Legen Sie die eigentliche Arbeit in gewöhnliche Java-Klassen in einer Bibliothek (einem Jar, das die Komponente mitbringt), und lassen Sie die Templates nur Objekte erzeugen, Einstellungen übergeben und Methoden aufrufen.

`tSQLScriptParser` folgt diesem Muster. Sein begin-Teil generiert einige wenige Zeilen, die die Klasse `de.jlo.talendcomp.dbtools.parser.SQLParser` aus der Bibliothek der Komponente verwenden:

```java
de.jlo.talendcomp.dbtools.parser.SQLParser tSQLScriptParser_1 = new de.jlo.talendcomp.dbtools.parser.SQLParser();
tSQLScriptParser_1.setIncludeComments(!false);
tSQLScriptParser_1.setUseScriptDetecting(true);
tSQLScriptParser_1.setDetectBindVariables(true);
...
tSQLScriptParser_1.parseScript("update mytable set somefield=1; call my_procedure();");
```

Das Parsen selbst wird überhaupt nicht generiert.

Vorteile:

| Logik in einer Bibliothek | Logik im Template |
|---|---|
| Normales Java: IDE-Unterstützung, Compiler-Prüfungen, Debugger | Zwei Java-Ebenen vermischt; Fehler zeigen sich erst nach der Generierung |
| Unit-Tests ohne Studio (siehe [8.5](08-build-tests-maven.md#85-test-der-java-bibliothek)) | Nur über generierten Code testbar |
| Eine Kopie des Codes im Jar | Eine Kopie in jedem Job, der die Komponente verwendet, für jede Instanz |
| Fehlerbehebung: neues Jar | Fehlerbehebung: jeden Job neu generieren und bauen |

Was in den Templates bleibt:

- Einstellungen und Schema lesen,
- Code, der vom Schema abhängt und typisiert sein muss (Felder von `rowXStruct` füllen, die die Bibliothek nicht kennen kann),
- die Schleifenstruktur (begin/end),
- Objekte über die `globalMap` zwischen Komponenten weitergeben.

`tReplaceNull` ist ein Grenzfall: Die Logik ist so klein, dass eine Hilfsklasse im generierten Code vertretbar ist, und das schemaabhängige Kopieren muss ohnehin generiert werden.

### Voll qualifizierte Klassennamen verwenden

Generierter Code wird in eine Klasse eingefügt, deren Imports Sie nicht kontrollieren. Schreiben Sie `de.jlo.talendcomp.dbtools.parser.SQLParser`, `java.util.List`, `java.math.BigDecimal`, keine Kurznamen. Die `imports` in der `jet`-Direktive gelten für den **Generator**, nicht für den Job.

## 7.2 Lesbarer generierter Code

Früher oder später lesen Anwender den generierten Code, meist wegen eines Fehlers. Machen Sie es ihnen leicht:

- Kommentieren Sie strukturelle Klammern: `} // close for loop`, `} // end of class`.
- Generieren Sie Kommentare, die die Einstellung hinter einem Zweig erklären: `// parse script of the given SQL text field`.
- Halten Sie die Einrückung des Template-Texts passend zur generierten Struktur.
- Generieren Sie keinen toten Code für abgeschaltete Optionen; verwenden Sie `<% if %>` im Generator statt `if (false)` im Job. (Eine Ausnahme: Werte wie `!false` in `tSQLScriptParser` sind harmlos und halten das Template einfach.)

## 7.3 Objekte zwischen Komponenten weitergeben

Komponenten, die zusammenarbeiten, etwa Familien nach dem Muster *öffnen → verwenden → schließen* (`tJSONDocOpen`, `tJSONDocOutput`, `tJSONDocSave`), teilen Objekte über die `globalMap`, mit der `cid` der besitzenden Komponente als Schlüssel:

```java
// tJSONDocOpen_1 begin: veröffentlichen
globalMap.put("tJSONDocOpen_1", tJSONDocOpen_1);

// tJSONDocOutput_1 begin: das in einem COMPONENT_LIST-Parameter gewählte Dokument holen
de.jlo.talendcomp.json.JsonDocument tJSONDocOutput_1 =
    (de.jlo.talendcomp.json.JsonDocument) globalMap.get("tJSONDocOpen_1");
```

Die verwendende Komponente lässt den Anwender den Besitzer über einen `COMPONENT_LIST`-Parameter wählen (gefiltert auf den passenden Komponententyp). Das Template erhält den eindeutigen Namen der gewählten Komponente und verwendet ihn als Schlüssel.

## 7.4 Logging

- Talend-Jobs können Log4j verwenden. Die Job-Einstellung steht dem Generator als `ElementParameterParser.getValue(node.getProcess(), "__LOG4J_ACTIVATE__")` zur Verfügung. Generieren Sie Log-Anweisungen nur, wenn sie `true` ist.
- Geben Sie im produktiven Code nicht pro Zeile etwas aus. Protokollieren Sie eine Zusammenfassung im end-Teil.
- Schreiben Sie Fehler in `<cid>_ERROR_MESSAGE` in der `globalMap`, wie es Studios eigene Komponenten tun.

## 7.5 Performance bei vielen Zeilen

Der main-Teil läuft einmal pro Zeile, unter Umständen millionenfach:

- Erledigen Sie alles, was nicht von der Zeile abhängt, im begin-Teil: Einstellungen auswerten, Muster kompilieren, Spalten nachschlagen, Formatierer erzeugen.
- Lassen Sie den Generator Einstellungen einmal zur Generierungszeit auflösen, statt sie zur Laufzeit im main-Teil zu prüfen (so wie `tReplaceNull`: keine Einstellung wird pro Zeile ausgewertet).
- Vermeiden Sie es, pro Zeile Objekte zu erzeugen, wenn sich eines wiederverwenden lässt.
- Vermeiden Sie `globalMap`-Zugriffe pro Zeile; holen Sie das Objekt einmal im begin-Teil in eine lokale Variable.

## 7.6 Kompatibilität über Studio-Versionen hinweg

- Verwenden Sie nur die Teile der Code-Generierungs-API, die auch Studios eigene Komponenten verwenden (`INode`, `ElementParameterParser`, `IConnection`, `IMetadataTable`, `IMetadataColumn`, `NodeUtil`, `JavaTypesManager`). Interne Klassen ändern sich zwischen Versionen.
- Talend 8 und Talaxie laufen mit Java 17. Kompilieren Sie die Bibliothek für Java 17 (`<release>17</release>`), sofern Sie nicht ältere Studios unterstützen müssen.
- Bibliotheks-Jars in den `IMPORTS` werden seit Talend 7 über Maven-Koordinaten aufgelöst. Verwenden Sie für jedes Jar die normale Maven-Ablage (siehe [8.4](08-build-tests-maven.md#84-das-maven-plugin-für-komponenten)).
- Benennen Sie Parameter einer veröffentlichten Komponente nicht um: Bestehende Jobs speichern ihre Einstellungen unter dem Parameternamen, und ein umbenannter Parameter verliert seinen Wert stillschweigend. Fügen Sie stattdessen neue Parameter mit einem sinnvollen Vorgabewert hinzu.

## 7.7 Checkliste für eine neue Komponente

- [ ] Deskriptor: Familie, Konnektoren mit Grenzen, `STARTABLE`, `HAS_CONDITIONAL_OUTPUTS` korrekt gesetzt
- [ ] Jeder Parameter hat eine Beschriftung in `_messages.properties`; `LONG_NAME` ist vorhanden
- [ ] Jede `SHOW_IF`-Bedingung wird auch im Template geprüft
- [ ] Alle generierten Variablen und `globalMap`-Schlüssel tragen die `cid`
- [ ] Der generierte Code verwendet voll qualifizierte Klassennamen
- [ ] Das Template funktioniert, wenn optionale Verbindungen fehlen
- [ ] Ressourcen werden in end geschlossen, mit finally als Sicherheitsnetz
- [ ] Rückgabewerte werden in begin/main (`FLOW`) oder end (`AFTER`) geschrieben, nie nur in finally
- [ ] Die Komponente funktioniert, wenn sie iteriert wird (begin–end laufen mehrmals)
- [ ] Die Logik liegt in der Bibliothek und hat Unit-Tests
- [ ] Die Templates werden ohne Studio getestet (Kapitel 8)

---

Zurück: [6. Vom JET-Template zum Job-Code](06-template-to-job-code.md) · Weiter: [8. Build-Prozess, Tests und Maven-Plugins](08-build-tests-maven.md)
