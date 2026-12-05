# 10. Quality requirements

This section lists the quality scenarios that matter for the lessons. The repository states no numeric targets, so the targets below are inferred from its structure. Nothing was run.

## Quality tree

```mermaid
flowchart LR
    quality["Quality"] --> usab["Usability"]
    quality --> port["Portability"]
    quality --> maint["Maintainability"]
    quality --> secu["Security"]
    usab --> qs02["QS-02"]
    port --> qs01["QS-01"]
    port --> qs03["QS-03"]
    port --> qs04["QS-04"]
    maint --> qs05["QS-05"]
    maint --> qs06["QS-06"]
    maint --> qs07["QS-07"]
    secu --> qs08["QS-08"]
```

## Quality scenarios

Each scenario reads: source, stimulus, response. The measure is `Target not defined` unless the repository states one.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Portability | A learner with a JDK compiles and runs one lesson file by the steps in `README.md`. Status: unverified, because the package lines may prevent `java X` from the same folder ([R-04](11-risks-and-technical-debt.md)) | Target not defined | FR-05 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-02 | Usability | A learner opens a lesson and finds the idea explained. Status: met by reading, since most lessons have comments or descriptive names | Target not defined | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-03 | Portability | A learner builds the Inheritance module with Maven on JDK 22. Status: unverified, not built | Target not defined | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-04 | Portability | A learner builds the Class And Objects module with Maven on JDK 25. Status: unverified, not built | Target not defined | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-05 | Maintainability | A contributor adds a lesson file to an existing topic folder. Status: met by structure, since lesson folders have no build file | No build or config change needed | NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-06 | Maintainability | A change in one Maven module needs no change in the other. Status: met by structure, since the modules share no code | No shared code or parent POM | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-07 | Maintainability (testability) | A change to a lesson is checked for correct output by an automated check on every change. Status: not met, no automated test exists ([R-01](11-risks-and-technical-debt.md)) | Target not defined | None stated (no NFR for tests) |
| QS-08 | Security | A reader of the repository finds no credential, token or key in the tracked files. Status: met by a keyword search on 2026-12-06, but there is no secret scanner | Target not defined | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Notes

- QS-01, QS-03 and QS-04 depend on the JDK version. The README says JDK 8 or later, but the Maven modules need 22 and 25. See [R-02](11-risks-and-technical-debt.md).
- No performance, availability or security targets are stated, because the repository runs only on a learner's machine and handles no data.

**Evidence:** `README.md`, `BASIC/`, `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml`, `docs/05-rtm/README.md`
