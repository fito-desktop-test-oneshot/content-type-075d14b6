# The orders endpoint and its failing check

You have just joined the team that looks after a small HTTP service. It does one thing: the
endpoint `GET /orders` answers with the orders, as JSON. The service is written in Kotlin, built
with Gradle, and it carries a test suite that describes how its responses are supposed to look.

The service is green on `main` in everyone's memory. It is not green now. One of the two checks in
the suite fails, and it has been failing since the last change to the endpoint. The team's
dashboard for the downstream orders feed has gone quiet in the same way: the integration that
consumes the feed is not receiving what it expects, and the logs on that side show it giving up on
the responses it gets back.

Nobody has looked at the failure closely yet. The ticket on your board is short — the reporter
described the symptom from the outside, the way the consumer sees it, and left the rest to whoever
picks it up. The test output is attached to the same ticket.

You have the checkout and the whole half-hour. What matters is that the service ends up serving a
response that describes itself correctly, and that the suite is green when you are done.
