<!-- translated from de/07-best-practices.md, revision 2026-12-24 -->

# 7. Best practices and patterns

## 7.1 Keep the generator small, move logic into a library

The most important rule: **the templates should generate calls, not algorithms.** Put the real work into ordinary Java classes in a library (a jar that the component brings along), and let the templates only create objects, pass settings and call methods.

`tSQLScriptParser` follows this pattern. Its begin part generates a few lines that use the class `de.jlo.talendcomp.dbtools.parser.SQLParser` from the component's library:

```java
de.jlo.talendcomp.dbtools.parser.SQLParser tSQLScriptParser_1 = new de.jlo.talendcomp.dbtools.parser.SQLParser();
tSQLScriptParser_1.setIncludeComments(!false);
tSQLScriptParser_1.setUseScriptDetecting(true);
tSQLScriptParser_1.setDetectBindVariables(true);
...
tSQLScriptParser_1.parseScript("update mytable set somefield=1; call my_procedure();");
```

The parsing itself is not generated at all.

Advantages:

| Logic in a library | Logic in the template |
|---|---|
| Normal Java: IDE support, compiler checks, debugger | Two levels of Java mixed; errors appear only after generation |
| Unit tests without Studio (see [8.5](08-build-tests-maven.md#85-testing-the-java-library)) | Testable only through generated code |
| One copy of the code in the jar | A copy in every job that uses the component, for every instance |
| Bug fix: new jar | Bug fix: regenerate and rebuild every job |

What remains in the templates:

- reading settings and the schema,
- code that depends on the schema and must be typed (filling `rowXStruct` fields, which the library cannot know),
- the loop structure (begin/end),
- passing objects between components through `globalMap`.

`tReplaceNull` is a borderline case: its logic is so small that a helper class in the generated code is acceptable, and the schema-specific copying has to be generated anyway.

### Use fully qualified class names

Generated code is pasted into a class whose imports you do not control. Write `de.jlo.talendcomp.dbtools.parser.SQLParser`, `java.util.List`, `java.math.BigDecimal`, not short names. The `imports` in the `jet` directive are for the **generator**, not for the job.

## 7.2 Readable generated code

Sooner or later users will read the generated code, usually because of an error. Make it easy:

- Comment structural braces: `} // close for loop`, `} // end of class`.
- Generate comments that explain the setting behind a branch: `// parse script of the given SQL text field`.
- Keep the indentation of the template text consistent with the generated structure.
- Do not generate dead code for disabled options; use `<% if %>` in the generator instead of `if (false)` in the job. (An exception: values like `!false`, as in `tSQLScriptParser`, are harmless and keep the template simple.)

## 7.3 Passing objects between components

Components that work together, such as *open → use → close* families (`tJSONDocOpen`, `tJSONDocOutput`, `tJSONDocSave`), share objects through `globalMap`, using the `cid` of the owning component as the key:

```java
// tJSONDocOpen_1 begin: publish
globalMap.put("tJSONDocOpen_1", tJSONDocOpen_1);

// tJSONDocOutput_1 begin: look up the document chosen in a COMPONENT_LIST parameter
de.jlo.talendcomp.json.JsonDocument tJSONDocOutput_1 =
    (de.jlo.talendcomp.json.JsonDocument) globalMap.get("tJSONDocOpen_1");
```

The using component lets the user pick the owner with a `COMPONENT_LIST` parameter (filtered to the right component type). The template gets the unique name of the chosen component and uses it as the key.

## 7.4 Logging

- Talend jobs can use Log4j. The job setting is available to the generator as `ElementParameterParser.getValue(node.getProcess(), "__LOG4J_ACTIVATE__")`. Generate log statements only if it is `true`.
- Do not print per row in production code. Log a summary in the end part.
- Write errors into `<cid>_ERROR_MESSAGE` in `globalMap`, as Studio's own components do.

## 7.5 Performance with many rows

The main part runs once per row, possibly millions of times:

- Do everything that does not depend on the row in the begin part: parse settings, compile patterns, look up columns, create formatters.
- Let the generator resolve settings once at generation time instead of checking them in the main part at runtime (as `tReplaceNull` does: no setting is evaluated per row).
- Avoid creating objects per row when one can be reused.
- Avoid `globalMap` lookups per row; get the object once in the begin part into a local variable.

## 7.6 Compatibility across Studio versions

- Use only the parts of the code generation API that Studio's own components also use (`INode`, `ElementParameterParser`, `IConnection`, `IMetadataTable`, `IMetadataColumn`, `NodeUtil`, `JavaTypesManager`). Internal classes change between versions.
- Talend 8 and Talaxie run on Java 17. Compile the library for Java 17 (`<release>17</release>`) unless you must support older Studios.
- Library jars in `IMPORTS` are resolved through Maven coordinates since Talend 7. Use the plain Maven location of each jar (see [8.4](08-build-tests-maven.md#84-the-component-maven-plugin)).
- Do not rename parameters of a released component: existing jobs store their settings by parameter name, and a renamed parameter silently loses its value. Add new parameters with a sensible default instead.

## 7.7 Checklist for a new component

- [ ] Descriptor: family, connectors with limits, `STARTABLE`, `HAS_CONDITIONAL_OUTPUTS` set correctly
- [ ] Every parameter has a label in `_messages.properties`; `LONG_NAME` is present
- [ ] Every `SHOW_IF` condition is checked in the template too
- [ ] All generated variables and `globalMap` keys carry the `cid`
- [ ] Generated code uses fully qualified class names
- [ ] The template works when optional connections are missing
- [ ] Resources are closed in end, with finally as a safety net
- [ ] Return values are written in begin/main (`FLOW`) or end (`AFTER`), never only in finally
- [ ] The component works when iterated (begin–end run several times)
- [ ] Logic lives in the library and is unit-tested
- [ ] Templates are tested without Studio (Chapter 8)

---

Previous: [6. From JET template to job code](06-template-to-job-code.md) · Next: [8. Build process, tests and Maven plugins](08-build-tests-maven.md)
