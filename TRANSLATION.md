# Translation Guide

The **German text in `de/` is the reference.** Changes are made there first. English (`en/`) and French (`fr/`) are translations of it and are kept in sync.

## Folder and file rules

- Every language folder contains the **same files with the same names** as `de/`. File names are not translated (`04-code-parts.md` stays `04-code-parts.md` in every language), so relative links between chapters keep working.
- Anchors to headings change with the translated heading text. When a chapter links to a heading in another chapter, update the anchor in the translation.
- Each translated file starts with a comment naming the German version it is based on, so outdated translations can be found:

  ```markdown
  <!-- translated from de/04-code-parts.md, revision 2026-12-24 -->
  ```

- A chapter that is not translated yet links to the German or English file instead of being left empty.
- Images (`images/`) and the example jobs (`examples/`) are shared by all languages. Link them with the same relative paths (`../images/...`, `../examples/...`). Screenshots show the Studio UI and stay as they are.

## Workflow for changes

1. Change the German file in `de/`.
2. Carry the change over to `en/` and `fr/` in the same commit, or note the outdated files in the commit message.
3. Update the revision date in the comment at the top of each translated file.

## What is translated and what is not

| Translate | Keep as it is |
|---|---|
| Body text, headings, table text, figure captions | Code blocks, file names, paths |
| Text in Mermaid diagrams that is plain language (box labels like "Studio" or "job runtime") | Identifiers in diagrams (`tReplaceNull_1`, `row1`, `begin`, `main`) |
| Comments in code examples only if they explain the concept, not if they are part of real source code | XML element and attribute names, connector types (`FLOW`, `SUBJOB_OK`) |
| | Names of Talend API classes and methods (`INode`, `ElementParameterParser`) |

The German text addresses the reader with "Sie"; the French text uses "vous".

## Fixed terms

Use these terms consistently. Terms that are names in Studio stay in English, because the Studio UI and log output use them in English.

| Deutsch | English | Français |
|---|---|---|
| Komponente | component | composant |
| Job | job | job |
| Subjob | subjob | sous-job (subjob) |
| Konnektor | connector | connecteur |
| Verbindung | connection / link | connexion / lien |
| Code-Teil (begin, main, end, finally) | code part (begin, main, end, finally) | partie de code (begin, main, end, finally) |
| Template | template | template / modèle |
| Code-Generator | code generator | générateur de code |
| Generierungszeit | generation time | moment de la génération |
| Laufzeit | runtime | exécution |
| Deskriptor (`_java.xml`) | descriptor | descripteur |
| Parameter | parameter | paramètre |
| Schema | schema | schéma |
| Zeile (Datensatz) | row | ligne |
| Flow / Datenfluss | flow | flux |
| Trigger | trigger | déclencheur (trigger) |
| Translator (Generator-Klasse) | translator (generator class) | translator (classe génératrice) |
| OnSubjobOk, OnComponentOk, RunIf … | unchanged | unchanged |
| globalMap, cid | unchanged | unchanged |
