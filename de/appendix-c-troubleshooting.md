# Anhang C: Fehlerbehebung

## Die Komponente erscheint nicht in der Palette

| Ursache | Prüfen |
|---|---|
| Falscher Ordner | Der Ordner für Benutzerkomponenten in den Studio-Einstellungen muss den Komponentenordner direkt enthalten: `<Benutzerordner>/tMyComponent/tMyComponent_java.xml` |
| Ordnername und Dateinamen weichen ab | Alle Dateien müssen mit dem Ordnernamen beginnen |
| Deskriptor ist kein gültiges XML | `_java.xml` in einem XML-Editor öffnen; das Studio-Fehlerlog prüfen |
| Komponenten nicht neu geladen | Studio neu starten oder die Komponenten neu laden |
| Namenskonflikt | Eine andere Komponente (mitgeliefert oder eigen) hat denselben Namen |
| Fehlender `LONG_NAME` oder fehlende Messages-Datei | `_messages.properties` prüfen |

## Eine Beschriftung zeigt einen rohen Schlüssel wie `MY_PARAM.NAME`

Der Schlüssel fehlt in `_messages.properties`. Die Messages-Prüfung des Maven-Plugins (`checkMessageProperties`) findet das beim Build.

## „The begin part of tMyComponent_1 compile with error, it can't generate any code“

Der Translator des Templates kompiliert nicht oder wirft zur Generierungszeit eine Exception.

1. Suchen Sie die eigentliche Meldung im Studio-Fehlerlog.
2. Schauen Sie sich den Quellcode des Translators in `<workspace>/.JETEmitters/src/org/talend/designer/codegen/translators/<familie>/` an.
3. Typische Ursachen: unausgeglichene `<% %>` oder Klammern, ein fehlender Import in der `jet`-Direktive, eine `NullPointerException`, weil eine Verbindung oder ein Parameter nicht existiert, eine `ClassCastException` bei `getObjectValue`.
4. Führen Sie die Template-Tests aus (`mock-talend-javajet`, Kapitel [8.6](08-build-tests-maven.md#86-test-der-jet-templates-ohne-studio)): Sie melden den Fehler mit Template-Datei und Zeile.

## Der Job kompiliert nicht

Das Template erzeugt falsches Java.

| Symptom | Typische Ursache |
|---|---|
| `Duplicate local variable x` | Eine Variable ohne `cid`-Suffix; zwei Instanzen in einem Subjob |
| `x cannot be resolved to a variable` | Eine Generator-Variable als Text statt als `<%=x%>` geschrieben; oder eine Variable aus begin in finally verwendet |
| `Syntax error on token "}"` | Unausgeglichene Klammern zwischen begin und end |
| `Unreachable code` | Code nach einem `throw` generiert |
| `cannot be resolved to a type` | Kurzer statt voll qualifizierter Klassenname; oder ein Jar fehlt in den `IMPORTS` |
| Strings ohne oder mit doppelten Anführungszeichen | Anführungszeichen um einen `TEXT`-Wert gesetzt, oder bei festem Text vergessen |

Finden Sie die Komponente im Reiter *Code* an ihren Markierungskommentaren `[tMyComponent_1 begin ] start`.

## Studio verwendet weiterhin alten Template-Code

Die Translatoren werden zwischengespeichert. Laden Sie die Komponenten neu; hilft das nicht, schließen Sie Studio und löschen Sie `<workspace>/.JETEmitters`.

## Der Job funktioniert in Studio, scheitert aber nach dem Export mit `NoClassDefFoundError`

Eine Bibliothek fehlt unter `CODEGENERATION/IMPORTS`. In Studio lag sie zufällig im Klassenpfad (zum Beispiel, weil eine andere Komponente sie mitbrachte). Erzeugen Sie die `IMPORTS` mit dem Maven-Plugin aus den Projektabhängigkeiten, und prüfen Sie, ob Laufzeitabhängigkeiten enthalten sind (`excludeScopes`).

## Eine ausgeblendete Einstellung verändert das Verhalten

Das Template liest einen Parameter, der durch sein `SHOW_IF` ausgeblendet ist. Ausgeblendete Parameter behalten ihren Wert. Prüfen Sie im Template dieselbe Bedingung (siehe [3.2](03-component-structure.md#show_if)).

## Eine Einstellung hat keine Wirkung

- Das Template liest einen anderen Namen, als der Deskriptor deklariert (Tippfehler in `__NAME__`). In Studio liefert ein solcher Zugriff kommentarlos `null`. `mock-talend-javajet` mit strikten Knoten meldet es.
- Der Parameter wurde im Deskriptor umbenannt; bestehende Jobs speichern noch den alten Namen.

## Rückgabewerte sind in der nächsten Komponente `null`

- Das Template schreibt sie nicht, oder unter einem anderen Schlüssel als `<cid>_<NAME>`.
- Sie werden im finally-Teil geschrieben, der nach RunIf und OnComponentOk läuft (siehe [5.6](05-connectors.md#56-runif)).
- Werte mit `AVAILABILITY="AFTER"` werden in einer Komponente desselben Flows gelesen, die vor dem end-Teil läuft.

## Ressourcen bleiben zu lange offen

Ressourcen, die nur im finally-Teil geschlossen werden, bleiben offen, bis alle folgenden Subjobs der OnSubjobOk-Kette fertig sind (siehe [5.4](05-connectors.md#onsubjobok)). Schließen Sie sie im end-Teil.

## Die Komponente scheitert nur, wenn sie iteriert wird, oder nur parallel

- begin öffnet etwas, das end nicht schließt: Jede Iteration hinterlässt ein Leck.
- Zustand wird in statischen Feldern oder `globalMap`-Schlüsseln ohne `cid` gehalten: Parallele Iterationen überschreiben sich gegenseitig.

---

Zurück zum [Inhalt](README.md)
