# OPS-4412 — the orders feed arrives as plain text

|  |  |
|---|---|
| **Status** | Open |
| **Priority** | High — downstream feed is down |
| **Reporter** | Ines Farrow, Integrations |
| **Component** | orders service |
| **Labels** | regression, http |

## What the integration sees

Since Tuesday's deploy of the orders service, our feed reader has stopped producing order records.
It still receives a response with a 200 status, and the bytes in it look exactly like the orders —
we can see the array of order objects in the captured payload. But our reader treats the response
as plain text and hands us a string where we expect parsed orders, so nothing downstream gets a
record.

## What we need

The response has to describe what it actually contains, so that a client reading it can parse it
without sniffing the bytes. Please make the orders endpoint's response line up with the orders it
serves.

## Acceptance criteria

- A client that reads the response's own description of its format can parse the payload without
  heuristics.
- The service's existing checks pass, and nothing else in the suite breaks.

## Notes

The endpoint itself returns the right orders — that part looks unchanged. We have not opened the
service's code; that side is yours.
