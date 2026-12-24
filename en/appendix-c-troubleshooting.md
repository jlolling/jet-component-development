<!-- translated from de/appendix-c-troubleshooting.md, revision 2026-12-24 -->

# Appendix C: Troubleshooting

## The component does not appear in the palette

| Cause | Check |
|---|---|
| Wrong folder | The user component folder in the Studio preferences must contain the component folder directly: `<user folder>/tMyComponent/tMyComponent_java.xml` |
| Folder name and file names differ | All files must start with the folder name |
| Descriptor is not valid XML | Open `_java.xml` in an XML editor; check the Studio error log |
| Components not reloaded | Restart Studio or reload the components |
| Name clash | Another component (built-in or custom) has the same name |
| Missing `LONG_NAME` or messages file | Check `_messages.properties` |

## A label shows a raw key like `MY_PARAM.NAME`

The key is missing in `_messages.properties`. The Maven plugin's message check (`checkMessageProperties`) finds this at build time.

## "The begin part of tMyComponent_1 compile with error, it can't generate any code"

The translator of the template does not compile or throws an exception at generation time.

1. Look in the Studio error log for the real message.
2. Look at the translator source in `<workspace>/.JETEmitters/src/org/talend/designer/codegen/translators/<family>/`.
3. Typical causes: unbalanced `<% %>` or braces, a missing import in the `jet` directive, a `NullPointerException` because a connection or parameter does not exist, a `ClassCastException` from `getObjectValue`.
4. Run the template tests (`mock-talend-javajet`, Chapter [8.6](08-build-tests-maven.md#86-testing-the-jet-templates-without-studio)): they report the error with template file and line.

## The job does not compile

The template produces wrong Java.

| Symptom | Typical cause |
|---|---|
| `Duplicate local variable x` | A variable without `cid` suffix; two instances in one subjob |
| `x cannot be resolved to a variable` | A generator variable written as text instead of `<%=x%>`; or a variable from begin used in finally |
| `Syntax error on token "}"` | Unbalanced braces between begin and end |
| `Unreachable code` | Code generated after a `throw` |
| `cannot be resolved to a type` | Short class name instead of fully qualified name; or a jar missing in `IMPORTS` |
| Strings without quotes, or with double quotes | Quotes added around a `TEXT` value, or missing around fixed text |

Find the component in the *Code* tab by its marker comments `[tMyComponent_1 begin ] start`.

## Studio keeps using old template code

The translators are cached. Reload the components; if that does not help, close Studio and delete `<workspace>/.JETEmitters`.

## The job works in Studio but fails after export with `NoClassDefFoundError`

A library is not listed in `CODEGENERATION/IMPORTS`. In Studio it happened to be on the classpath (for example because another component brought it). Generate the `IMPORTS` with the Maven plugin from the project dependencies, and check that runtime dependencies are included (`excludeScopes`).

## A hidden setting changes the behaviour

The template reads a parameter that is hidden by its `SHOW_IF`. Hidden parameters keep their value. Check the same condition in the template (see [3.2](03-component-structure.md#show_if)).

## A setting has no effect

- The template reads a different name than the descriptor declares (typo in `__NAME__`). In Studio such a read returns `null` silently. `mock-talend-javajet` with strict nodes reports it.
- The parameter was renamed in the descriptor; existing jobs still store the old name.

## Return values are `null` in the next component

- The template does not write them, or writes a different key than `<cid>_<NAME>`.
- They are written in the finally part, which runs after RunIf and OnComponentOk (see [5.6](05-connectors.md#56-runif)).
- `AVAILABILITY="AFTER"` values are read in a component of the same flow, which runs before the end part.

## Resources stay open too long

Resources closed only in the finally part stay open until all following subjobs of the OnSubjobOk chain have finished (see [5.4](05-connectors.md#onsubjobok)). Close them in the end part.

## The component fails only when iterated, or only in parallel

- Begin opens something that end does not close: each iteration leaks.
- State is kept in static fields or `globalMap` keys without `cid`: parallel iterations overwrite each other.

---

Back to [contents](README.md)
