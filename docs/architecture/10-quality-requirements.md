# 10. Quality Requirements

## Quality tree

```mermaid
flowchart LR
    quality["Quality"] --> learn["Learnability"]
    quality --> run["Runnability"]
    quality --> simple["Simplicity"]
    quality --> maint["Maintainability"]
    quality --> verify["Verifiability"]
    learn --> l1["Comments explain each idea"]
    run --> r1["One file runs with a JDK"]
    simple --> s1["No third-party dependencies"]
    maint --> m1["Modules change independently"]
    verify --> v1["Automated checks"]
```

## Quality scenarios

The targets below are inferred from the repository's structure. The repository states no numeric targets. Status shows what the static reading shows. Nothing was run.

| ID | Quality | Scenario | Target (inferred) | Status |
|----|---------|----------|-------------------|--------|
| QS-01 | Runnability | A learner with a JDK compiles and runs one lesson file by the steps in `README.md` | Runs and prints the output in the file's comments or code | Unverified: the package line in lesson files may prevent `java X` from the same folder (see [R-04](11-risks-and-technical-debt.md)) |
| QS-02 | Learnability | A learner opens a lesson and finds the idea explained | Each lesson has a short comment or a clear name for each concept | Met by reading: most lessons have comments or descriptive names |
| QS-03 | Runnability | A learner builds the Inheritance module with Maven | `mvn package` succeeds on JDK 22 | Unverified: not built |
| QS-04 | Runnability | A learner builds the Class_And_Objects module with Maven | `mvn package` succeeds on JDK 25 | Unverified: not built |
| QS-05 | Maintainability | A contributor adds a lesson file to an existing topic folder | No build file or config change is needed | Met by structure: lesson folders have no build file |
| QS-06 | Maintainability | A change in one Maven module needs no change in the other | No shared code or parent POM | Met by structure: the two modules share no code |
| QS-07 | Verifiability | A change to a lesson is checked for correct output | An automated check runs on every change | Not met: no automated test exists |

## Notes

- QS-01, QS-03 and QS-04 depend on the JDK version. The README says JDK 8 or later, but the Maven modules need 22 and 25. See [R-02](11-risks-and-technical-debt.md).
- No performance, availability or security targets are stated, because the repository runs only on a learner's machine and handles no data.
