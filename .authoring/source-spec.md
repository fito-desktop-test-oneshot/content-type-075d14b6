# Source spec — The wrongly-labelled orders response

Scenario: **greenfield**. Case type: **diagnostic**. Case version: `1.0.0`.
Case contract: `.case/` at the repository root (committed on `main`).
Solution branch (per `.case/solution.yaml`): `case/solution-v1.0.0`.

This document states what the case-project source must be. It is executed outside Fito; every value
it depends on — file paths, test names, gate commands, expected output — is stated inline.

## 1. Project

A small Kotlin service that answers `GET /orders` with the orders as JSON. It is the service the
situation documents describe: a team-owned HTTP service with a two-check test suite, where one check
covers the payload's shape and one covers the format the response announces.

**Stack (toolchain, major lines only)**

| tool | line | provided by | what the build must do |
|---|---|---|---|
| JDK | 21 | **learner** | compile and test on JDK 21 **or newer** — the line is a floor, with no ceiling |
| Gradle | 9 | project | the wrapper records the creator's installed Gradle 9.x; no version is pinned in this document |
| Kotlin | 2 | project | the Kotlin JVM plugin, resolved to the newest 2.x release at scaffold time |
| probe-075d14b6 | 1 | project | the technology the service models — see the note in §5 |

**Layout** (repository root; `.case/` and `.authoring/` sit beside it)

```text
settings.gradle.kts
build.gradle.kts
gradle/wrapper/…            gradle-wrapper.jar, gradle-wrapper.properties
gradlew, gradlew.bat
.gitignore                  build/, .gradle/, and other build outputs
README.md
src/main/kotlin/App.kt          the service and its one endpoint
src/main/kotlin/HttpServer.kt   the in-repo HTTP surface the endpoint and tests use
src/test/kotlin/ContentTypeTest.kt
src/test/kotlin/OrderTest.kt
```

**The HTTP surface, exactly as the fetched knowledge shows it.** The endpoint and the tests are
written against these shapes — from `concept:probe-075d14b6.media-type`'s `code_example`
(`server.get("/orders") { exchange -> exchange.header("Content-Type", …); exchange.body(…) }`) and
its `terminology_mapping` (the test reads `response.mediaType`):

- `HttpServer(port: Int)` — constructed with a port; `.get(path: String, handler: (Exchange) -> Unit)`
  returns the same server (so `HttpServer(7000).get("/orders") { … }` is one expression);
  `.start()` starts it; `.request(path: String): Response` dispatches **in process**, with no socket,
  so tests need no free port.
- `Exchange` — the per-request object the handler receives: `.header(name: String, value: String)`
  and `.body(text: String)`.
- `Response` — what `.request` returns: `.mediaType: String` (the announced `Content-Type`, `""` when
  none was announced), `.body: String`, `.status: Int` (defaults to `200`).

Package for all sources: `orders`.

**Build requirements** (each one load-bearing — a gate cannot run without it):

- The Kotlin JVM plugin and JUnit 5, with `tasks.test { useJUnitPlatform() }`.
- `testRuntimeOnly("org.junit.platform:junit-platform-launcher")` — Gradle 9 does not bundle it, and
  without it `./gradlew test` reports no tests found instead of running them.
- Test logging that prints **both** passing and failing tests —
  `testLogging { events("passed", "failed", "skipped") }` — because the `automated` rubric criterion
  is scored from what the command prints: it must be able to see that a check passed, not only which
  ones failed.
- JDK 21 as a **floor with no ceiling**: set the Kotlin `jvmTarget` to 21 and Java's
  `targetCompatibility` to 21, and do **not** declare a `jvmToolchain(21)` — a toolchain spec demands
  exactly that JDK, while the learner is promised 21 *or newer*.
- No patch pins: resolve the newest Kotlin 2.x plugin release and the wrapper's Gradle 9.x from the
  creator's install at scaffold time. Do not copy a patch version from this document.

**Fiction the tree must tell.** README: a team-owned service, `GET /orders` answers with the orders as
JSON, run the checks with `./gradlew test`. Nothing in the tree may hint at the defect or its repair.

## 2. Starter state — the branch carrying `.case/` (`main`)

The learner receives this state. It must realize `.case/starter_state/known_state.yaml` exactly.

**Defect.** In `src/main/kotlin/App.kt`, inside the `/orders` handler, the response announces:

```kotlin
exchange.header("Content-Type", "text/plain")
```

while the body it writes is a JSON array. That single value is the whole defect: one line, one string.

**Observable contract** (must hold exactly):

- `./gradlew test` exits **non-zero**.
- `ContentTypeTest > answers with a JSON media type` **fails**, and its failure message reads
  `expected:<application/json> but was:<text/plain>`.
- `OrderTest > returns the orders as a JSON array` **passes**.
- The summary reads `2 tests completed, 1 failed`.
- `./gradlew build` fails only at the test task: compilation is clean. This is the
  `build_status: failing` of `known_state.yaml`.

**Must not be present on the starter branch:** the repaired handler, any comment naming the media
type as wrong, a TODO/FIXME pointing at the line, and — importantly — **no git history containing the
repaired version**. The starter state is the *first* commit that carries the project sources, so
`git log -p` reveals nothing (see plan steps 6–8).

## 3. Solution state — `case/solution-v1.0.0`

The same project with the one-line repair: the handler announces `application/json` for the JSON body
it serves. No test, build file, or payload change.

**Gates** (verbatim from `.case/rubric.yaml`):

| criterion | weight | command | passing condition |
|---|---|---|---|
| `response-format-announced` | 70 | `./gradlew test` | The task exits 0 and its printed result reports no failing test; the response-format check appears as passing. |
| `diagnosis-explained` | 30 | *(ai — no command)* | Scored from the learner's written diagnosis; exemplar guidance lives in `.case/solution/notes.md`. |

**Deliverables demonstrated by the solution branch** (`.case/task/deliverables.yaml`):

- `code_change` — `src/main/kotlin/App.kt` announces a media type that matches the JSON body.
- `tests_passing` — `./gradlew test` exits 0 with both checks passing.
- `written_explanation` — no build artifact: the exemplar is `.case/solution/notes.md` § *What each
  criterion should see*. The solution branch carries no separate explanation file.

**Acceptable variation.** Announcing the media type through a helper on the server surface (e.g. a
`json(...)` convenience that sets header and body together) is a better repair and equally
acceptable, **provided** `Response.mediaType` still reports `application/json` and no test changes.

## 4. Constraints (from `.case/task/constraints.md`)

- The build files and the test sources are fixed: the starter state must already carry everything the
  repair needs, so the learner never adds a dependency or edits a test.
- The payload stays as it is — the orders array is not the problem, and the tests assert its content.
- Keep the suite green, not quieter: no test suppression, no removed assertions.
- The learner's change is confined to the service's own sources — in practice, to `App.kt`.

## 5. Notes and known gaps

- **The `probe-075d14b6` toolchain entry names the subject technology, not a resolvable artifact.**
  There is no published library to depend on, so the project *implements* the HTTP surface the
  technology's component documents (`HttpServer` / `Exchange` / `Response` above) in
  `src/main/kotlin/HttpServer.kt`. Nothing in this document claims a dependency coordinate.
- **The API surface is grounded, the transport is not.** The fetched component fixes the API shape,
  not how bytes reach a socket. `start()` may open a `ServerSocket`, or be a documented no-op: only
  `.request()` is exercised by the gates. Keep it honest and small.
- **The technology's version 1 carries no `description`**, so the toolchain could not be
  cross-checked against compatibility prose — nothing was contradicted, nothing was confirmed.
