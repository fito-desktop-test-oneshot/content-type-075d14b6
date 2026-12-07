# Starting point

The checkout is the orders service as it stands after the last change to its orders endpoint. It
builds, and the bulk of its test suite passes.

Two checks cover the orders endpoint: one asserts the shape of the payload it serves, and one
asserts the format the response announces for that payload. The payload check passes. The format
check fails, and it is the only failing test in the suite.

`./gradlew test` therefore exits non-zero today. The build itself compiles cleanly; it is the test
task that fails.
