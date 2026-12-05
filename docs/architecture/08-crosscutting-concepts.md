# 8. Crosscutting Concepts

| Concept | How the repository handles it | Where to look |
|---------|------------------------------|---------------|
| Authentication and authorisation | Not applicable: there are no users, accounts or protected resources | (none) |
| Validation | The age setter in `BASIC/OOP/EncapsulationExample.java` rejects a value of zero or less by printing a message and keeping the old value | `BASIC/OOP/EncapsulationExample.java` |
| Error handling | No exception handling is written. No `try` block appears in the 34 Java files | All Java files |
| Logging | Not applicable: output goes to `System.out` with `println` | All Java files |
| Persistence | Not applicable: no file, database or cache is used | (none) |
| Configuration | No configuration files. Only the Maven properties for Java level and encoding | Both pom.xml files |
| Encoding | UTF-8 is set for the Maven modules | `project.build.sourceEncoding` in both pom.xml files |
| Naming and packages | Lesson packages match their folder names. Maven modules use `org.example`. Classes use PascalCase | [ADR-0005](../adr/0005-package-per-topic-folder.md) |
| Object design | Fields are private in the encapsulation example and package-visible in most others. Getters and setters are written by hand | `BASIC/OOP/EncapsulationExample.java`, `BASIC/OOP/BluePrint.java` |
| Internationalisation | Not applicable: all text is English | (none) |
| Concurrency | Not applicable: no threads are used | (none) |
| Testing | No automated test exists. No test folder is present | (none) |
| Secrets | No credential, token or key was seen in the files read. No secret scanner is configured in the repository | (none) |

Related: [ADR-0004](../adr/0004-jdk-standard-library-only.md) explains why the code uses only the standard library, so none of these concerns is handled by a framework.
