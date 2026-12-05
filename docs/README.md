# OOPS documentation

This folder holds the project documentation for the OOPS repository. The repository is a collection of Java lesson programs for Java basics and object-oriented programming. The code is in the repository root and its subfolders. The root [README.md](../README.md) is the entry point for learners.

## What is in this folder

| Path | Holds |
|------|-------|
| [architecture/](architecture/README.md) | The arc42 architecture documentation in 12 sections |
| [adr/](adr/README.md) | Architecture Decision Records, with an index, a template and one file per decision |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | The requirements traceability matrix, linking each requirement to its design, code and tests |

Related project documents outside this folder:

- [ARCHITECTURE.md](../ARCHITECTURE.md) at the repository root describes the stack, folder map and conventions.
- [CLAUDE.md](../CLAUDE.md) at the repository root lists the build commands and the files to read first.

## Docs as code

The documentation follows these rules:

1. Docs live in the repository, next to the code they describe.
2. Docs are Markdown files. Diagrams are Mermaid blocks that render on GitHub.
3. A change to the code that changes its design or behaviour updates the docs in the same pull request.
4. A new architectural decision gets a new ADR in the adr folder. An accepted ADR is never rewritten. A changed decision supersedes the old record, and the old record's status says so.
5. Every new requirement gets a row in the traceability matrix in the requirements folder.
6. Facts in the docs come from the code, the configuration or the README. A claim that is inferred is marked `(inferred)`.

## Status

The docs describe the repository as it was on 2026-12-05. Dates in the ADRs are `unknown` because the repository does not record them.
