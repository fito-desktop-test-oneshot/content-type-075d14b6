# Before you build

The build fetches Gradle, the Kotlin plugin and the libraries itself, so there is one thing to
install:

- **JDK 21 or newer** — `./gradlew test` runs on the JDK that is on your `PATH`.

Check it with `java -version`. Nothing else needs installing: the Gradle wrapper downloads the rest
on the first build, which takes a moment the first time.
