# AGENTS.md — `judo-requirement-report-annotation/src/main/java/hu/blackbelt/judo/requirement/report/annotation`

Annotations that link tests to requirement ids for the requirement report. Both have `SOURCE` retention, so they are read only by the annotation processor at compile time.

| File | Purpose |
| --- | --- |
| `Requirement.java` | `@Requirement` annotation with `String[] reqs()`, targeting `METHOD` and `TYPE`. `SOURCE` retention. |
| `TestCase.java` | `@TestCase` annotation with `String value()`, targeting `METHOD`. `SOURCE` retention. |
