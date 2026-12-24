<!-- translated from de/README.md, revision 2026-12-24 -->

# Developing JET-based Talend Components

## Contents

### Part I – Foundations
1. [Introduction](01-introduction.md)
2. [JET: a template-based Java code generator](02-jet-code-generator.md)

### Part II – Component Anatomy
3. [Structure of a component](03-component-structure.md)
4. [The code parts: begin, main, end, finally](04-code-parts.md)

### Part III – Connectors and Job Integration
5. [Connectors and where they act in the job](05-connectors.md)
6. [From JET template to job code](06-template-to-job-code.md)

### Part IV – Practice
7. [Best practices and patterns](07-best-practices.md)
8. [Build process, tests and Maven plugins](08-build-tests-maven.md)

### Appendices
- A. [Descriptor XML reference](appendix-a-descriptor-reference.md)
- B. [Code generation API reference](appendix-b-api-reference.md)
- C. [Troubleshooting](appendix-c-troubleshooting.md)
- D. [Glossary](appendix-d-glossary.md)
- E. [Maven plugin reference](appendix-e-maven-plugin-reference.md)

## About the examples

The examples come from real, published components, so you can open the complete sources:

| Component | Role in this guide | Source |
|---|---|---|
| `tReplaceNull` | Main running example: a small processing component with begin, main and end | [talendcomp_tReplaceNull](https://github.com/jlolling/talendcomp_tReplaceNull) |
| `tSQLScriptParser` | Component that opens a loop and drives an `ITERATE` connection | [talendcomp_tSQLScriptParser](https://github.com/jlolling/talendcomp_tSQLScriptParser) |
| `tJSONDocInputStream` | Component that closes a file in its finally part | [talendcomp_tJSONDoc](https://github.com/jlolling/talendcomp_tJSONDoc) |

The example jobs are small test jobs that you can build yourself in a few minutes with these components and standard Talend components. Section [1.3](01-introduction.md#13-examples-used-in-this-guide) describes each of them.

The Talend internals described here (framework templates, translator classes, enums) were checked against Talend Studio 8.0.1. Talaxie uses the same code generator.
