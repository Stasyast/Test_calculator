# AGENTS.md

## Cursor Cloud specific instructions

This repo is a tiny standalone Java CLI arithmetic calculator (no web server, no
database, no external services). Prompts/messages are in Russian, so use a UTF-8
console.

- Toolchain: JDK 21 and Maven 3.8 are preinstalled on the base image. The `pom.xml`
  targets Java 17; JDK 21 compiles the Java 17 target fine, so a separate JDK 17 is
  not required.
- IMPORTANT build quirk: sources live in `src/main/Java` (capital `J`), which does
  NOT match Maven's default `src/main/java`. On case-sensitive Linux, `mvn compile`
  runs "successfully" but produces zero `.class` files. There is also no run plugin
  configured. Build and run directly with `javac`/`java` instead:
  - Build: `javac -encoding UTF-8 -d build src/main/Java/*.java`
  - Run (main class `Demo_Bra`, default package): `java -cp build Demo_Bra`, then type
    an expression (e.g. `2*3-1`) on stdin, or pipe it: `echo '2*3-1' | java -cp build Demo_Bra`
- Running the app overwrites the tracked file `Result.txt` in the repo root with the
  last evaluated expression. Restore it with `git checkout -- Result.txt` if you don't
  intend to change it.
- Tests: there are no automated tests (no `src/test`, no JUnit). Testing is manual via
  stdin/stdout and inspecting `Result.txt`.
- `commons-cli` is declared in `pom.xml` but is unused by the source.
- `build/` and `target/` are git-ignored.
