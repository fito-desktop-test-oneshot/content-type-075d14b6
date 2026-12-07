# Constraints

- Work only inside the service's own source tree. The build files and the test sources stay as they
  are — the tests express what the service promises, and changing them changes the promise.
- Do not add dependencies; the tools the build already declares are the ones available to you.
- Keep the payload the endpoint serves as it is. The orders themselves are not the problem, and a
  client downstream still expects them.
- Leave the suite green, not merely quieter: suppressing a failing check is not a fix.
