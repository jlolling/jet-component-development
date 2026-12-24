# Example jobs

`jet-doc-example-jobs.zip` contains the example jobs used in the guide, as Talend repository items (`.item`, `.properties`, `.screenshot`). It is not a built job. Import it in Talend Studio or Talaxie with *Import items* (right-click *Job Designs*).

| Job | Components needed |
|---|---|
| `test_tReplaceNull` | [tReplaceNull](https://github.com/jlolling/talendcomp_tReplaceNull) |
| `sqlscript_parser_scenario` | [tSQLScriptParser](https://github.com/jlolling/talendcomp_tSQLScriptParser) |
| `test_tPostgresqlTableTransfer_parallel` | [tPostgresqlTableTransfer](https://github.com/jlolling/talendcomp_tDBTableTransfer) |
| `test_tJSONDocOutput_null_empty` | [tJSONDocOpen, tJSONDocOutput, tJSONDocSave](https://github.com/jlolling/talendcomp_tJSONDoc) |

The other components are part of Studio. Install the custom components before importing, otherwise Studio shows the jobs with missing components.

Connection data and passwords were removed from the jobs. The database jobs are meant to be generated and read (*Code* tab), not run.

The documentation explains how to use the jobs: [de/01-introduction.md](../de/01-introduction.md#13-beispiele-in-diesem-leitfaden) (Deutsch), [en/01-introduction.md](../en/01-introduction.md#13-examples-used-in-this-guide) (English).
