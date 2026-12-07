# The service's test run as it stands

```text
$ ./gradlew test

> Task :test

OrderBodyTest > returns the orders as a JSON array PASSED
ContentTypeTest > answers with a JSON media type FAILED
    java.lang.AssertionError: expected:<application/json> but was:<text/plain>
        at ContentTypeTest.answers with a JSON media type(ContentTypeTest.kt:12)

2 tests completed, 1 failed

> Task :test FAILED

BUILD FAILED in 1s
```

The run above is the state of the checkout you are about to open. The binary output is left exactly
as the build prints it.
