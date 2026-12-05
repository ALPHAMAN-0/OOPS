# Architecture Decision Records

Architecture Decision Records (ADRs) explain why the repository is built the way it is. Each record is one decision. Records are never rewritten once accepted. A changed decision gets a new record, and the old record's status changes to `superseded by ADR-NNNN`.

New records use [template.md](template.md). Numbering continues from the last row below.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | unknown |
| [0002](0002-standalone-java-examples-per-concept.md) | Teach each concept as a standalone Java file | accepted | unknown |
| [0003](0003-independent-maven-modules-without-parent-pom.md) | Use independent Maven modules without a parent POM | accepted | unknown |
| [0004](0004-jdk-standard-library-only.md) | Use only the JDK standard library | accepted | unknown |
| [0005](0005-package-per-topic-folder.md) | Use one package per lesson folder | accepted | unknown |

The dates are `unknown` because the repository does not record when each decision was made. The records were reconstructed from the code on 2026-12-05. See [docs/README.md](../README.md) for the rules.
