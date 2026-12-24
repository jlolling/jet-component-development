# Entwicklung JET-basierter Talend-Komponenten

## Inhalt

### Teil I – Grundlagen
1. [Einführung](01-introduction.md)
2. [JET: ein Template-basierter Java-Code-Generator](02-jet-code-generator.md)

### Teil II – Aufbau einer Komponente
3. [Struktur einer Komponente](03-component-structure.md)
4. [Die Code-Teile: begin, main, end, finally](04-code-parts.md)

### Teil III – Konnektoren und Einbindung in den Job
5. [Konnektoren und wo sie im Job wirken](05-connectors.md)
6. [Vom JET-Template zum Job-Code](06-template-to-job-code.md)

### Teil IV – Praxis
7. [Bewährte Vorgehensweisen und Muster](07-best-practices.md)
8. [Build-Prozess, Tests und Maven-Plugins](08-build-tests-maven.md)

### Anhänge
- A. [Referenz des Deskriptor-XML](appendix-a-descriptor-reference.md)
- B. [Referenz der Code-Generierungs-API](appendix-b-api-reference.md)
- C. [Fehlerbehebung](appendix-c-troubleshooting.md)
- D. [Glossar](appendix-d-glossary.md)
- E. [Referenz des Maven-Plugins](appendix-e-maven-plugin-reference.md)

## Zu den Beispielen

Die Beispiele stammen aus echten, veröffentlichten Komponenten. Die vollständigen Quellen sind öffentlich zugänglich:

| Komponente | Rolle in diesem Leitfaden | Quelle |
|---|---|---|
| `tReplaceNull` | Durchgehendes Hauptbeispiel: eine kleine Verarbeitungskomponente mit begin, main und end | [talendcomp_tReplaceNull](https://github.com/jlolling/talendcomp_tReplaceNull) |
| `tSQLScriptParser` | Komponente, die eine Schleife öffnet und eine `ITERATE`-Verbindung steuert | [talendcomp_tSQLScriptParser](https://github.com/jlolling/talendcomp_tSQLScriptParser) |
| `tJSONDocInputStream` | Komponente, die im finally-Teil eine Datei schließt | [talendcomp_tJSONDoc](https://github.com/jlolling/talendcomp_tJSONDoc) |

Die Beispieljobs sind kleine Testjobs, die als Archiv zum Import in Studio bereitstehen. Abschnitt [1.3](01-introduction.md#13-beispiele-in-diesem-leitfaden) beschreibt jeden einzelnen.

Die hier beschriebenen Interna von Talend (Framework-Templates, Translator-Klassen, Enums) wurden mit Talend Studio 8.0.1 überprüft. Talaxie verwendet denselben Code-Generator.
