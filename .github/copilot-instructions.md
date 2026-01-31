# GitHub Copilot / AI agent instructions for this repository

Purpose: Provide concise, actionable guidance so an AI coding agent can be immediately productive with this repository.

## Quick repo summary
- Minimal Java repository containing a single file: `Demo.java` (top-level `Demo` class in the default package).
- No build tool (Maven/Gradle) or test framework is configured.
- This repository appears to be a small demonstration or starter snippet rather than a full application.

## Primary goals for an AI agent ✅
- Make non-breaking, focused edits to `Demo.java` (fix bugs, add small features, or improve clarity).
- If introducing new structure (packages, build tool, tests), propose the change in a PR and include migration steps.

## Build & run (concrete examples) 🔧
- Compile (create classes in `out` directory):
  - Windows (cmd/Powershell): `javac -d out Demo.java`
- Run the class (ensure `out` is on the classpath):
  - `java -cp out Demo`
- Quick local smoke test: compile with `javac` and run `java` manually before opening a PR.

## Testing guidance 💡
- There are no tests presently. If you add tests, prefer JUnit 5 and include a basic build tool (Maven or Gradle) so tests can be run reproducibly.
- When adding tests, add a single failing test first (to demonstrate the intent), then implement the production fix and ensure the test passes.

## Conventions & safe-change rules ⚠️
- Files are currently in the default package. Avoid renaming or moving `Demo.java` into a named package without a clear PR explaining the change (moving to `src/main/java` + package layout is acceptable but should be discussed).
- Keep changes small and well-scoped (single behavior or bug per PR). Document reasoning in the PR description.
- Prefer edits that are discoverable and reversible (no large repository reorganization in a single PR).

## When to propose larger changes
- If introducing a build tool, include:
  - A migration plan (where sources will live, how to run builds/tests locally)
  - A minimal `pom.xml` or Gradle `build.gradle` and a README snippet with commands for local dev (e.g., `mvn test`, `mvn compile`, `./gradlew test`).

## Files & locations to reference in PRs
- `Demo.java` (root) — primary source file to modify or use as an example.

## Do / Don't (quick checklist) ✅/❌
- ✅ Run `javac` and `java` locally before opening a PR
- ✅ Add a short description in the PR explaining why changes are necessary
- ✅ When adding infra (build, tests), include example commands in the README and update this file
- ❌ Don’t perform major repo reorganizations without a proposal PR
- ❌ Don’t assume a CI setup; ask for maintainers’ preferences before adding CI config

---

If any of the listed assumptions are incorrect (e.g., there is a preferred build tool or coding style), tell me which part to change and I will update this file. Would you like me to also add an example `pom.xml` or `build.gradle` to demonstrate how tests would be added?