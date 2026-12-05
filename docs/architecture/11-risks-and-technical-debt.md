# 11. Risks and Technical Debt

Each risk below was seen in the source or the configuration. Each row has a suggested mitigation. Nothing was run to confirm the risks, so the inferred ones say so.

| ID | Risk | Evidence | Suggested mitigation |
|----|------|----------|----------------------|
| R-01 | No automated tests. A change to a lesson can break its output without anyone noticing | No test folder and no test dependency in either pom.xml | Add a small check per module, or a script that compiles and runs each lesson and compares its output. Adding a test library changes [ADR-0004](../adr/0004-jdk-standard-library-only.md) |
| R-02 | The JDK requirement is stated wrongly. `README.md` says JDK 8 or later, but the Maven modules need JDK 22 and 25 | `README.md` (Prerequisites), both pom.xml files | State the JDK version for each part of the repository in `README.md` |
| R-03 | Same-named classes in one package. Files in the same folder define the same top-level class names, so they cannot be compiled together | In `BASIC/OOP`, `Animal` is defined in three files, `Dog` in three and `Cat` in two. `BASIC/OOP/BluePrint.java` defines `Pen` and `Student` | Keep one concept per package, or rename the classes. Do not compile a whole folder with one javac command. This is inferred from the source and has not been run |
| R-04 | Run instructions and package lines can disagree. A lesson with a `package` line may not run with `java X` from its folder | Package lines in all lesson folders, and the run steps in `README.md` (inferred, not run) | Document a compile and run command that matches each package line, or move the lesson files to a folder layout that matches their package |
| R-05 | Class files written by `javac` into the lesson folders are not ignored by Git | Root `.gitignore` lists only .DS_Store, Thumbs.db and node_modules. The lesson folders have no `.gitignore` | Add a pattern for compiled class files to the root `.gitignore` |
| R-06 | Misspelled names in paths and code. The words Inharitance and Probelms appear in a folder name, and ParametersMethrod in a class name. Some comments have typos | Folder `Java OOPS and Some Probelms/Inharitance`, `BASIC/Methods/ParametersMethrod.java`, and the comment in `BASIC/Basic/MultipleVariables.java` | Rename in one change and update every link in `README.md`, `ARCHITECTURE.md` and this docs set. Renames break links, so do them together |
| R-07 | The two Maven modules cannot be combined. Both use group ID `org.example` and the package `org.example` with a `Main` class | Both pom.xml files and both Main.java files | Rename the package or the group ID before any merge. See [ADR-0003](../adr/0003-independent-maven-modules-without-parent-pom.md) |
| R-08 | Documentation drift. The README tables are written by hand. The Maven modules are not listed in `README.md`. Root notes (files named BASIC_ and _Module) repeat the structure in another format | `README.md` contents section, root note files | Keep one list of lesson files and modules. Add the two modules to `README.md`. Link the root notes from `docs/` or remove duplicates |

## Technical debt summary

- Items R-01, R-03 and R-05 need work before the repository can be checked automatically.
- Item R-02 is a documentation error. A reader on a JDK older than 22 will hit it when building a Maven module.
- Items R-06 and R-07 make the repository harder to reuse, but they do not stop a learner from running the code.
