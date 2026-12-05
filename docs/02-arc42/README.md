# 2. arc42: architecture

The OOPS lesson repository is a set of Java teaching programs and two small Maven projects. It has no server, database or deployment. The arc42 sections describe its structure, constraints, decisions and risks in the 12 standard sections.

| § | Section | Summary for this repository |
|---|---------|-----------------------------|
| 01 | [Introduction and goals](01-introduction-and-goals.md) | Teaches Java basics and OOP through small runnable programs; learners and the maintainer are the stakeholders |
| 02 | [Architecture constraints](02-architecture-constraints.md) | Java only, JDK 8+ for lessons, Java 22 and 25 for the two modules, no dependencies |
| 03 | [Context and scope](03-context-and-scope.md) | Learners run the programs on a JDK; the maintainer edits the files; no runtime services |
| 04 | [Solution strategy](04-solution-strategy.md) | Standalone lesson files, standard library only, two independent Maven modules |
| 05 | [Building block view](05-building-block-view.md) | Four lesson folders and two Maven modules, with their source paths |
| 06 | [Runtime view](06-runtime-view.md) | Three scenarios: compile and run a lesson, run a Maven demo, encapsulation rejects a bad age |
| 07 | [Deployment view](07-deployment-view.md) | Runs on the learner's machine only; no hosting, no environment variables |
| 08 | [Crosscutting concepts](08-crosscutting-concepts.md) | Console output, one validation example, no persistence, no tests |
| 09 | [Architecture decisions](09-architecture-decisions.md) | Index of the five ADRs, linked to the [ADR folder](../04-adr/README.md) |
| 10 | [Quality requirements](10-quality-requirements.md) | Learnability, portability, maintainability, with scenarios and gaps |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | No tests, a wrong JDK statement, class-name clashes, misspelled names |
| 12 | [Glossary](12-glossary.md) | Java and OOP terms used in the lessons, plus the docs acronyms |

## Quick tour

For a ten-minute overview, read [§1 Introduction and goals](01-introduction-and-goals.md), [§3 Context and scope](03-context-and-scope.md), [§4 Solution strategy](04-solution-strategy.md) and [§5 Building block view](05-building-block-view.md). The diagrams are in the [C4 model](../03-c4-model/README.md).

Requirements are traced in the [RTM](../05-rtm/README.md).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `BASIC/`, `Java OOPS and Some Probelms/`
