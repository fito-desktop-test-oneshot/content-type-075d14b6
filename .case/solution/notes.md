# Solution notes (evaluator only)

## The defect

`App.kt` registers the orders endpoint and composes its response in two independent statements:
`exchange.header("Content-Type", "text/plain")` followed by `exchange.body("""[{...}]""")`. The body
is a JSON array; the announced media type is plain text. The two statements agree with each other
only by convention, and nothing in the framework checks them against the payload — which is why the
payload is right and the response is wrong.

## Intended approach

Change the media type the handler announces so it matches the representation it serves —
`application/json` — and leave the payload, the routes and the tests untouched. Setting the media
type through whatever mechanism the framework offers for a structured response (rather than a bare
header string) is the better repair, and worth extra credit in review, but the criterion scores the
observable outcome, not the technique.

## What each criterion should see

- **response-format-announced** (`./gradlew test`, 70): the run reports `ContentTypeTest > answers
  with a JSON media type` as passing. `OrderBodyTest` must still pass — it did before. Full green
  (`exit 0`) earns the top rung.
- **diagnosis-explained** (ai, 30): the learner's account locates the cause in the response metadata
  the endpoint announces, not in the payload, the client, or the test. A correct explanation of the
  downstream consequence — a client selecting its parser from the announcement — is the top rung.

## Traps to watch for

- Editing `ContentTypeTest` so it expects `text/plain`. This inverts the promise; it must score 0 on
  the automated criterion (the suite may go green, so check the diff), and is worth a note in review.
- Dropping or weakening `OrderBodyTest`, or removing the header altogether so a client falls back to
  sniffing. Both leave the contract unmet even when the suite is green.
- "Fixing" the payload instead of the metadata: reformatting the bytes to be plain text.
