# AGENTS.md — `judo-requirement-report-test/src/test/java/hu/blackbelt/judo/requirement/test`

Tests for `RequirementProcessor`: annotated fixture methods, a missing-option check and checks of the two generated CSV reports.

| File | Purpose |
| --- | --- |
| `TestRequirementProcessor.java` | JUnit class: fixtures `test00`–`test07`, tests `testReal01`–`testReal03`. `testReal01` checks the missing-`reportPath` error. `testReal02` and `testReal03` read the two CSV reports from the `reportPath` property. `test05` lacks `@Test` and asserts `false`. `readCsv` drops the cause. |
