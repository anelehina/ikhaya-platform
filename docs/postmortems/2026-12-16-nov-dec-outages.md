# Postmortem: outages between 17 November and 13 December 2026

**Date written:** 16 December 2026
**Format:** Blameless

## Summary

The resume site and ikhaya were unreachable six times between 17 November and 13 December 2026, for about 39 hours in total. Monitoring alerted every time and every outage recovered. Afterwards, each cause was confirmed from the server's own logs rather than guessed.

## Impact

Measured from outside by the site's uptime check: **95.16% availability over 30 days**. No data was lost.

## Causes

| Cause | Outages | Share of downtime |
| --- | --- | --- |
| The server lost power | 2 | about 15 hours |
| A mains power cut took the home network down | 1 | about 8 hours |
| The upstream internet connection was down | 3 | about 16 hours |

## How the causes were found

- **Boot records** separate "the server went down" from "the server stayed up and only the network dropped".
- **Network traffic in the logs** showed whether the local network was still working during each outage.
- **Outside and inside agree:** the uptime check's figure matches the outages the alerts recorded.

## What went well

- Every outage was detected and alerted on.
- The logs were enough to find every cause without guesswork.

## What went wrong

- The two longest server-down outages had a cause that could have been caught early: there was no warning while it was building up.
- The upstream outages are outside our control, and nothing at home can prevent them.

## Actions

- **Added an early-warning alert** for the server-power cause, and proved it with a drill: it emailed during the fault and resolved after the fix.
- **Fixed the physical setup** so the same cause is unlikely to recur.
- **Set an availability target (SLO) of 99.5%**, measured from outside. All user-visible downtime counts against it, whatever the cause.
- Further power and connectivity resilience work is tracked privately.

## Lessons

- A server that is down can't report why. Monitoring from outside shows *that* it happened; the server's own logs, read afterwards, show *why*.
- The obvious suspect is not always the cause. Three outages looked like Wi-Fi problems but were upstream outages.
- An SLO measures what visitors experience. A third-party cause changes the response (redundancy, or a lower target), not the score.
