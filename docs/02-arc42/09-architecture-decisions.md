# 9. Architecture decisions

This section indexes the architecture decisions. Each decision has its own MADR file in the [ADR folder](../04-adr/README.md), which is the source for status and dates.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [ADR-0002](../04-adr/0002-standalone-java-examples-per-concept.md) | Teach each concept as a standalone Java file | accepted | 2024-12-01 |
| [ADR-0003](../04-adr/0003-independent-maven-modules-without-parent-pom.md) | Use independent Maven modules without a parent POM | accepted | 2026-04-23 |
| [ADR-0004](../04-adr/0004-jdk-standard-library-only.md) | Use only the JDK standard library | accepted | 2026-04-23 |
| [ADR-0005](../04-adr/0005-package-per-topic-folder.md) | Use one package per lesson folder | accepted | 2024-12-01 |

The dates for ADR-0002 to ADR-0005 are the earliest git evidence for each decision. The records were backfilled from the code and converted to MADR; their reasoning is partly reconstructed and marked `(inferred)`.

**Evidence:** `docs/04-adr/`, git history of `BASIC/` and the two `pom.xml` files
