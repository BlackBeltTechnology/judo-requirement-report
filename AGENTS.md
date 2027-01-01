# JUDO Requirement Report - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/judo-requirement-report
**License:** Eclipse Public License 2.0 (EPL-2.0)
**Java Version:** 21
**Build System:** Maven 3.9.4 with Maven Wrapper (`./mvnw`)

1. Provides `@Requirement` and `@TestCase` Java annotations for tagging test methods with requirement IDs and test-case identifiers
2. Includes a compile-time annotation processor that generates semicolon-separated CSV traceability reports (`requirements-report.csv` and `testcases-report.csv`)
3. Validates annotation correctness at compile time — checks for missing `@Test`, duplicate test-case IDs, empty requirement arrays, and missing `@TestCase`
4. Integrates seamlessly into Maven builds via the `-AreportPath` compiler argument
5. Part of the [judo-community](https://github.com/BlackBeltTechnology/judo-community) ecosystem

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
judo-requirement-report/
├── judo-requirement-report-annotation/   # Annotation definitions
│   └── src/main/java/.../annotation/
│       ├── Requirement.java              # @Requirement(reqs={"REQ-001"})
│       └── TestCase.java                 # @TestCase("TC-001")
├── judo-requirement-report-processor/    # Annotation processor
│   └── src/main/java/.../processor/
│       ├── RequirementProcessor.java     # Main processor (entry point)
│       ├── AnnotatedElement.java         # Wraps & validates annotated elements
│       └── RequirementReportRow.java     # CSV row data class
├── judo-requirement-report-test/         # End-to-end tests
│   └── src/test/java/.../test/
│       └── TestRequirementProcessor.java # Test data + verification tests
├── .github/                              # CI workflows & templates
│   └── workflows/                        # GitHub Actions (build, release, etc.)
├── openspec/                             # OpenSpec configuration
├── pom.xml                               # Parent POM
├── mvnw / mvnw.cmd                       # Maven wrapper
└── logback-test.xml                      # Test logging configuration
```

## Core Modules

### Annotation Layer

| Module | Type | Purpose |
|--------|------|---------|
| `judo-requirement-report-annotation/` | Library | Defines `@Requirement` and `@TestCase` annotations with `SOURCE` retention — available only during compilation, zero runtime footprint |

### Processing Layer

| Module | Type | Purpose |
|--------|------|---------|
| `judo-requirement-report-processor/` | Annotation Processor | Discovers `@Requirement`/`@TestCase` at compile time, validates usage, checks uniqueness of test-case IDs, and generates two CSV reports via OpenCSV. Registered automatically via `@AutoService(Processor.class)` |

### Test Layer

| Module | Type | Purpose |
|--------|------|---------|
| `judo-requirement-report-test/` | Integration Test | Contains annotated test methods that serve as processor input data. During compilation, CSV files are generated to `target/classes/`. JUnit tests then parse and verify the CSV content using Hamcrest matchers |

## Technology Stack

### Core Technologies
- **Java 21** — language level and compilation target
- **Java Annotation Processing API** (`javax.annotation.processing`) — compile-time code analysis
- **Google Auto Service 1.0.1** — automatic `META-INF/services/javax.annotation.processing.Processor` registration
- **OpenCSV 5.7.1** — CSV file generation with semicolon separator
- **Google Guava 30.0-jre** — utility library

### Build & Quality
- **Maven 3.9.4** with Maven Wrapper
- **JUnit Jupiter 5.5.1** — testing framework
- **Hamcrest 2.2** — matcher-based test assertions
- **Mockito 5.25.0** — mocking framework
- **JaCoCo 0.8.16** — code coverage
- **Lombok 1.18.48** — boilerplate reduction
- **SLF4J 2.0.16 + Logback 1.5.12** — logging
- **flatten-maven-plugin 1.3.0** — CI-friendly `${revision}` version handling
- **maven-bundle-plugin 5.1.8** — OSGi bundle support

## Build Commands

```sh
# Full build (compile + test + install)
./mvnw clean install

# Run tests only
./mvnw clean test

# Run a single test class
./mvnw -pl judo-requirement-report-test test -Dtest=TestRequirementProcessor

# Run a single test method
./mvnw -pl judo-requirement-report-test test -Dtest=TestRequirementProcessor#testReal02

# Skip submodules (build parent POM only)
./mvnw clean install -DskipModules=true
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `modules` | Activates submodules (active by default unless `-DskipModules=true`) |
| `generate-checksum` | Generates artifact checksum CSV/XML (active by default unless `-Dignore_checksum=true`) |
| `sign-artifacts` | Signs artifacts for release using sign-maven-plugin |
| `release-dummy` | Deploys to local filesystem (`/tmp/`) for testing |
| `release-judong` | Deploys to judong Nexus repository |
| `release-central` | Deploys to Maven Central via Sonatype OSSRH |
| `generate-github-asciidoc-diagrams` | Generates PlantUML diagrams from AsciiDoc documentation |
| `update-source-code-license` | Updates EPL 2.0 license headers in source files |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Parent POM — defines shared dependencies, plugin management, profiles, and module list |
| `logback-test.xml` | Logback configuration for test execution logging |
| `mvnw` / `mvnw.cmd` | Maven wrapper scripts (no global Maven install required) |
| `.github/workflows/build.yml` | Main CI workflow — build, test, deploy, tag, release |
| `.github/workflows/release.yml` | Manual release trigger workflow |
| `judo-requirement-report-test/pom.xml` | Configures `-AreportPath` compiler arg and `reportPath` system property for surefire |

## Development Environment

**Required:**
- Java 21 JDK
- Maven 3.9.4+ (or use included `./mvnw`)

**Processor configuration note:** Consuming projects must pass `-AreportPath=<directory>` to the Java compiler for the processor to know where to write CSV files. The test module demonstrates this:

```xml
<plugin>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <compilerArgs>
            <arg>-AreportPath=${project.basedir}/target/classes</arg>
        </compilerArgs>
    </configuration>
</plugin>
```

## Git Workflow

- **Main Branch:** `develop`
- **Versioning:** `${revision}` property (currently `1.0.0-SNAPSHOT`), resolved by flatten-maven-plugin
- **Branching:** GitFlow — `develop`, `feature/JNG-xxx`, `release/x.y.z`, `bugfix/JNG-xxx`, `hotfix/JNG-xxx`, `master`
- **Commit rule:** Every commit must reference a JIRA ticket (`JNG-xxx`)
- **CI:** GitHub Actions on self-hosted `judong` runner, deploys to judong Nexus

## Important Notes

1. Both annotations have `SOURCE` retention — they exist only at compile time and are not present in compiled bytecode or at runtime
2. The `RequirementProcessor` requires the `-AreportPath` compiler argument. It throws a `RuntimeException` with a helpful error message if missing
3. The test module's `TestRequirementProcessor.java` serves a dual purpose: its annotated methods (`test00`–`test07`) are processor input data, while `testReal01`–`testReal03` are JUnit tests that verify the generated CSV files
4. CSV files use semicolons as separators (not commas), configured via OpenCSV's `CSVParserBuilder`
5. The processor validates test-case ID uniqueness across all annotated methods — duplicate IDs are flagged in the status column with the names of conflicting methods
6. The `@Requirement` annotation can be placed on methods or types; `@TestCase` is method-only

## Related Documentation

- [README.md](README.md) — Project introduction and quick start
- [CONTRIBUTING.md](CONTRIBUTING.md) — Development setup and contribution guidelines
- [.github/CIFLOW.md](.github/CIFLOW.md) — Detailed CI/CD workflow with Mermaid diagrams

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

Which files need a row: files in a directory that has an `AGENTS.md`. Files in the repository root need none, and files
in an existing directory without an `AGENTS.md` need none until it gets one; never add them to this file. A new source
directory gets its own `AGENTS.md`. Without the `kb_*` tools, search with `rg` and read the files directly.

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a deleted file that still
has a row, and in `src/` also a new file without a row, a new directory without an `AGENTS.md`, and a new row that
names a missing file. It does not ask for changes to `pom.xml` rows. With `--mode warn` in the workflow it only reports, with `--mode fail` it fails the pull request.
Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop` (`origin/master` in a repository
without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
