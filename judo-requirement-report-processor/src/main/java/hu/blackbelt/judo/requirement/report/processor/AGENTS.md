# AGENTS.md — `judo-requirement-report-processor/src/main/java/hu/blackbelt/judo/requirement/report/processor`

Compile-time annotation processor that reads `@Requirement` and `@TestCase` and writes the test-case and requirement CSV reports.

| File | Purpose |
| --- | --- |
| `AnnotatedElement.java` | Package-private wrapper of an annotated `Element`. Builds `elementName` from the enclosing and simple names, reads `@TestCase` and `@Requirement`, and sets the result strings. The constructor throws `RuntimeException` when the element has no `@Requirement`. `compareTo` sorts by test case id, then element name. |
| `RequirementProcessor.java` | `RequirementProcessor` (`@AutoService`, `RELEASE_11`) for `Requirement` and `TestCase`. Requires the `reportPath` option and throws with setup instructions when it is missing. Writes `testcases-report.csv` and `requirements-report.csv`, separator `;`. A duplicate test case id group is reported only when a later id differs, so a group at the end of the sorted list is never reported. |
| `RequirementReportRow.java` | Package-private CSV row of `testMethod`, `testCaseId`, `status` and `reqId`. `toRequirementReportRowStringArray` writes an empty string for a null `reqId`. |
