# Architecture Decision Records

This folder records the significant technical decisions of the OOPS lesson repository in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted. An accepted record is never rewritten. A changed decision gets a new record, and the old record's status changes to `superseded by ADR-NNNN`.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-standalone-java-examples-per-concept.md) | Teach each concept as a standalone Java file | accepted | 2024-12-01 |
| [0003](0003-independent-maven-modules-without-parent-pom.md) | Use independent Maven modules without a parent POM | accepted | 2026-04-23 |
| [0004](0004-jdk-standard-library-only.md) | Use only the JDK standard library | accepted | 2026-04-23 |
| [0005](0005-package-per-topic-folder.md) | Use one package per lesson folder | accepted | 2024-12-01 |

The dates for 0002 to 0005 are the earliest git evidence for each decision. They were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06. Decision 0001 is the record of this practice itself.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and add it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
