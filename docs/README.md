# OOPS: documentation

OOPS is a collection of Java lesson programs on language basics and object-oriented programming, plus two small Maven projects. The main technology is Java: JDK 8 or later for the lessons, and JDK 22 and 25 for the two modules.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or building it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are outside `docs/`. The docs above link to them and do not copy them.

- [README.md](../README.md): the reading guide and the topic tables for learners.
- [ARCHITECTURE.md](../ARCHITECTURE.md): the stack, folder map and conventions.
- [CLAUDE.md](../CLAUDE.md): build notes and the files to read first, for coding assistants.
- [Instruction.md](../Instruction.md): a project note at the root, not covered by these docs.
- Root topic notes `BASIC_Basic.md`, `BASIC_DataType.md`, `BASIC_Methods.md`, `BASIC_OOP.md`, `Class_And_Objects_Module.md` and `Inharitance_Module.md`: short notes on each lesson folder and module.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `dafba7d` | Whole repository. Migrated from the 2026-12-05 layout: arc42 moved to `02-arc42/`, ADRs to `04-adr/` in MADR 4.0, RTM to `05-rtm/`, and the C4 model and Docs as Code pillars added |
| 2026-12-05 | `2b57b85` | Whole repository, first pass: arc42, ADRs in the Nygard format, and RTM (the docs were committed as `dafba7d`; the code is unchanged between the two) |
