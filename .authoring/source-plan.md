# Source plan — The wrongly-labelled orders response

Ordered, verifiable steps that build the case-project source outside Fito. Execute in order, from the
case working directory (the repository root, beside `.case/`). Every step has a verification: a
command and its expected, observable outcome. Do not skip a check — a step without a passing check is
not done.

Terminal states:

- **starter** — `main`, carrying `.case/` and the project with the defect. Gate **fails** as
  specified.
- **solution** — `case/solution-v1.0.0`, the same project with the one-line repair. Gate **passes**.

Path dependency: the solution branch is cut from the *working* project (steps 1–5), so the working
state is proved green **before** the defect exists.

---

## Step 1 — Scaffold the Gradle project

**Intent.** A complete, buildable Kotlin project on the declared toolchain, with a test runner that
Gradle 9 can actually execute.

**Files.**

- `settings.gradle.kts` — `rootProject.name = "orders-service"`.
- `build.gradle.kts`:
  - `plugins { kotlin("jvm") version "«newest 2.x»" }` — resolve the newest Kotlin 2.x release from
    the plugin portal at scaffold time; do **not** copy a patch version from the spec.
  - `repositories { mavenCentral() }`.
  - `kotlin { compilerOptions { jvmTarget.set(org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_21) } }`
    and `java { sourceCompatibility = JavaVersion.VERSION_21; targetCompatibility = JavaVersion.VERSION_21 }`.
    **No `jvmToolchain(...)`** — JDK 21 must be a floor, not an exact demand.
  - `dependencies { testImplementation(kotlin("test")); testRuntimeOnly("org.junit.platform:junit-platform-launcher") }`
    — Gradle 9 bundles no launcher, and a missing one silently yields "no tests found".
  - `tasks.test { useJUnitPlatform(); testLogging { events("passed", "failed", "skipped") } }` — the
    `automated` criterion is scored from printed output, so passing tests must be named.
- `.gitignore` — `build/`, `.gradle/`, `*.iml`, `.idea/`. It must **not** ignore `.case/` or
  `.authoring/`.
- The wrapper, generated from the creator's installed Gradle 9 (plain `gradle wrapper`, no
  `--gradle-version`, so it records that exact 9.x install): `gradlew`, `gradlew.bat`,
  `gradle/wrapper/gradle-wrapper.jar`, `gradle/wrapper/gradle-wrapper.properties`.

**Verification.**

```bash
java -version          # 21 or newer
./gradlew --version    # "Gradle 9." on the first line
./gradlew help         # BUILD SUCCESSFUL
```

## Step 2 — Write the in-repo HTTP surface

**Intent.** The API the endpoint and the tests are written against, exactly as the fetched component
documents it (package `orders`).

**File.** `src/main/kotlin/HttpServer.kt`:

- `class Exchange` with `fun header(name: String, value: String)` and `fun body(text: String)`,
  recording what the handler sets.
- `class Response(val status: Int, val mediaType: String, val body: String)`.
- `class HttpServer(private val port: Int)` with:
  - `fun get(path: String, handler: (Exchange) -> Unit): HttpServer` — registers the handler and
    returns `this`;
  - `fun request(path: String): Response` — dispatches **in process** to the registered handler,
    defaulting `status` to `200` and `mediaType` to `""` when the handler announced none;
  - `fun start()` / `fun stop()` — a small real transport (or a documented no-op); nothing in the
    gates exercises it.

**Verification.**

```bash
./gradlew compileKotlin   # BUILD SUCCESSFUL
```

## Step 3 — Write the endpoint, working

**Intent.** The orders service in its correct form, so the solution branch has something true to
carry.

**File.** `src/main/kotlin/App.kt` (package `orders`):

```kotlin
fun main() {
    val server = HttpServer(7000)
    server.get("/orders") { exchange ->
        exchange.header("Content-Type", "application/json")
        exchange.body("""[{"id":1,"total":42.00}]""")
    }
    server.start()
}
```

**Verification.** `./gradlew compileKotlin` → `BUILD SUCCESSFUL`.

## Step 4 — Write the two checks

**Intent.** The suite the situation's test output describes: one check on the payload, one on the
announced format. Class and test names are contract values — they appear in
`.case/starter_state/known_state.yaml` and in the situation's log.

**Files.**

- `src/test/kotlin/ContentTypeTest.kt` — class `ContentTypeTest`, one test function
  ``fun `answers with a JSON media type`()``, asserting
  `assertEquals("application/json", response.mediaType)` against
  `HttpServer(7000).get("/orders") { … }.request("/orders")`.
- `src/test/kotlin/OrderTest.kt` — class `OrderTest`, one test function
  ``fun `returns the orders as a JSON array`()``, asserting the response body equals
  `[{"id":1,"total":42.00}]` (parse or compare, but assert the orders, not the media type).

Both tests build the app the same way in their field initialiser, as the situation's log shows.

**Verification.**

```bash
./gradlew test
```

Expected: `BUILD SUCCESSFUL`, and the printed log contains **both**
`OrderTest > returns the orders as a JSON array PASSED` and
`ContentTypeTest > answers with a JSON media type PASSED`, with `2 tests completed`.
If the log prints no test names at all, `testLogging` from step 1 is missing — fix it before going on.

## Step 5 — README and clean tree

**Intent.** The fiction's front page, and a tree that starts from a known state.

**Files.** `README.md` — what the service does (`GET /orders` answers with the orders as JSON), how to
run the checks (`./gradlew test`), and the fact that the JDK must be 21 or newer. No mention of
content types being wrong, no TODO, no hint of a defect.

**Verification.**

```bash
grep -rn "text/plain" README.md src/ ; echo "exit: $?"   # exit: 1 — no matches
git status --porcelain                                    # only the files this plan created; build/ and .gradle/ absent
```

## Step 6 — Commit the working state on the solution branch

**Intent.** The working project exists and is committed **where the learner will never read it** —
the solution branch only. `main` must not carry a commit that contains the repair.

**Actions.**

```bash
git switch -c case/solution-v1.0.0      # cut from main, which already carries .case/
git add -A
git commit -m "Add the orders service with its test suite"
```

**Verification.**

```bash
git rev-parse --abbrev-ref HEAD          # case/solution-v1.0.0
git status --porcelain                   # empty
./gradlew test                           # BUILD SUCCESSFUL, 2 tests, 0 failed
```

## Step 7 — Realize the starter state on `main`

**Intent.** `main` carries the same project with the single defect, as its first covering commit.

**Actions.**

```bash
git switch main
git restore --source=case/solution-v1.0.0 --worktree --staged .   # bring the working files over
```

Then edit one line in `src/main/kotlin/App.kt`:

```diff
-        exchange.header("Content-Type", "application/json")
+        exchange.header("Content-Type", "text/plain")
```

Nothing else changes: not the payload, not the tests, not the build files, not the README.

**Verification.**

```bash
git diff --cached --stat     # one file changed once the edit is added; the payload and tests untouched
grep -n "Content-Type" src/main/kotlin/App.kt    # shows text/plain
```

## Step 8 — Prove the starter contract

**Intent.** `.case/starter_state/known_state.yaml` realized exactly: one named failing test, nothing
else failing, build failing at the test task.

**Verification.**

```bash
./gradlew test ; echo "exit: $?"     # exit: 1
```

Expected output, in full agreement with the contract:

```text
ContentTypeTest > answers with a JSON media type FAILED
    java.lang.AssertionError: expected:<application/json> but was:<text/plain>
OrderTest > returns the orders as a JSON array PASSED
2 tests completed, 1 failed
BUILD FAILED
```

Also check `./gradlew compileKotlin` still reports `BUILD SUCCESSFUL` — the tree compiles; only the
test task fails (`build_status: failing`).

Then commit the starter state on `main`:

```bash
git add -A
git commit -m "Add the orders service with its test suite"
git status --porcelain        # empty
```

## Step 9 — Final verification pass

**Intent.** Both terminal states are real, and the starter branch leaks nothing.

**Verification.**

```bash
# starter state
git switch main
./gradlew test                        # exit 1; exactly the failure of step 8
grep -rn "application/json" src/main/ ; echo "exit: $?"   # exit: 1 — the repair is absent from the sources

# the repair is absent from main's history, too
git log --oneline                     # two commits: .case/, then the service
git log -p -- src/main/kotlin/App.kt | grep -c "application/json"   # 0

# solution state
git switch case/solution-v1.0.0
./gradlew test                        # BUILD SUCCESSFUL, 2 tests, 0 failed
git status --porcelain                # empty

git switch main                       # leave the tree on the starter state
```

**Done when** every line above prints the stated outcome, `.case/` is byte-identical to commit
`9c76c34` on both branches, and no plan step left a modification outside the project sources.

---

## Hand-back to Fito

After the source work, back in the Fito TUI:

1. Refine `.case/artifacts.yaml` against the now-real tree (roles for `src/main/kotlin/App.kt` as
   `target`, the tests as `evidence`, build files as `reference`/`do-not-touch`) and update
   `.case/solution/notes.md` if the implementation differed from the intended approach.
2. Re-run **Generate the case** over the finished tree — its re-validate mode — for the fresh
   attestation.
3. Run **Publish** — push, register, publish.
