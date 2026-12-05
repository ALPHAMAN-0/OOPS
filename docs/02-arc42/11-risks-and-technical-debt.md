# 11. Risks and technical debt

This section lists the risks and debt seen in the code and configuration, highest priority first. Nothing was run to confirm them, so the inferred ones say so.

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R-01 | No automated tests. A change to a lesson can break its output without anyone noticing | No test folder and no test dependency in either `pom.xml` | High: wrong examples reach learners unnoticed | Add a script that compiles and runs each lesson and compares its output, or a small test per module. A test library would change [ADR-0004](../04-adr/0004-jdk-standard-library-only.md) |
| R-02 | The JDK requirement is stated wrongly. `README.md` says JDK 8 or later, but the Maven modules need JDK 22 and 25. The Inheritance module's IDE setting is 25 while its `pom.xml` targets 22 | `README.md` (Prerequisites), both `pom.xml` files, `Java OOPS and Some Probelms/Inharitance/.idea/misc.xml` | Medium: a reader on an older JDK hits a build error | State the JDK version for each part of the repository in `README.md`. Align the IDE level with the `pom.xml` |
| R-03 | Same-named classes in one package. Files in the same folder define the same top-level class names, so they cannot be compiled together | In `BASIC/OOP`, `Animal` is defined in three files, `Dog` in three and `Cat` in two. `BASIC/OOP/BluePrint.java` defines `Pen`, `Student` and `Employee` (inferred from the source, not run) | Medium: a folder cannot be compiled with one `javac` command | Keep one concept per package, or rename the classes. Do not compile a whole folder with one `javac` command |
| R-04 | Run instructions and package lines can disagree. A lesson with a `package` line may not run with `java X` from its folder | Package lines in all lesson folders, and the run steps in `README.md` (inferred, not run) | Medium: a learner cannot run the lesson as documented | Document a compile and run command that matches each package line, or move the lesson files to a folder layout that matches their package |
| R-05 | Class files written by `javac` into the lesson folders are not ignored by Git | Root `.gitignore` lists only `.DS_Store`, `Thumbs.db` and `node_modules`. The lesson folders have no `.gitignore` | Low: stray files can be committed | Add a pattern for compiled class files to the root `.gitignore` |
| R-06 | Misspelled names in paths and code. The words `Inharitance` and `Probelms` appear in folder names, and `ParametersMethrod` in a class name. Some comments have typos | `Java OOPS and Some Probelms/Inharitance`, `BASIC/Methods/ParametersMethrod.java`, the comment in `BASIC/Basic/MultipleVariables.java` | Low: harder to find files and to read | Rename in one change and update every link in `README.md`, `ARCHITECTURE.md` and the docs set. Renames break links, so do them together |
| R-07 | The two Maven modules cannot be combined. Both use group ID `org.example` and the package `org.example` with a `Main` class | Both `pom.xml` files and both `Main.java` files | Low: limits reuse, does not stop a learner | Rename the package or the group ID before any merge. See [ADR-0003](../04-adr/0003-independent-maven-modules-without-parent-pom.md) |
| R-08 | Documentation drift. The README tables are written by hand. The Maven modules are not listed in `README.md`. Root notes (files named `BASIC_*` and `*_Module`) repeat the structure in another format | `README.md` contents section, root note files | Low: the lists can disagree with the files | Keep one list of lesson files and modules. Add the two modules to `README.md`. Link the root notes from `docs/` or remove duplicates |
| R-09 | Committed IDE settings. Each module commits its `.idea/` folder, and `misc.xml` names a local JDK | `Java OOPS and Some Probelms/*/.idea/misc.xml` | Low: local machine settings are shared | Ignore `.idea/` in the module `.gitignore` files, or keep only the shared settings |

## Technical debt summary

- R-01, R-03 and R-05 need work before the repository can be checked automatically.
- R-02 is a documentation error. A reader on a JDK older than 22 will hit it when building a Maven module.
- R-06 and R-07 make the repository harder to reuse, but they do not stop a learner from running the code.

**Evidence:** `README.md`, `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml`, `BASIC/OOP/`, `BASIC/Methods/ParametersMethrod.java`, `.gitignore`
