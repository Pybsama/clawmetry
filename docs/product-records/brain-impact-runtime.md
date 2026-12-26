# Scope the Sessions at risk card to the selected runtime

## Why

A user monitoring one runtime can see another runtime's session counts.
The Brain activity stream changes when the runtime changes. The card above
the stream reads all runtimes, and the previous counts can stay visible for
the remainder of the badge refresh interval.

This follows the runtime filter rule in [FLYWHEEL.md](../../FLYWHEEL.md)
section 1c and the card described in [#2008](https://github.com/vivekchand/clawmetry/issues/2008).

## Behavior and checks

1. Read only the selected runtime's sessions before applying the existing
   scan and classification limits. Keep all runtimes when none is selected.
   Compare two active runtimes and a quiet one, including a session outside
   the first 500 rows across all runtimes.
2. Switch the card with the live activity stream. Hide the previous counts
   immediately. A quiet runtime or a failed read after a switch leaves no
   counts from the previous selection. Exercise a switch while another read
   is pending, including switching back before the first result arrives.
3. Preserve the existing refresh interval for repeated loads of the same
   selection. Verify that switching only refreshes this card in addition
   to the stream. Keep unrelated badges and reconnect behavior unchanged.

## Design and limits

In `routes/sessions.py`, pass the existing runtime query parameter to the
daemon's session outcome read. Keep classification, the one hour window on
the card, response fields and limits unchanged. Filtering an aggregate in
the browser would lose the session identities needed to count it correctly.

In `clawmetry/static/js/app.js`, send the selected runtime with the impact
request. Refresh on a runtime change even if other badges are still loading.
Only a current request may update the current card.

Each runtime switch can cause one extra bounded read. This covers the local
Brain card. It does not change the hosted service, other badges, stored data
or billing. Reverting the route and client changes restores the previous
node-wide behavior without migrating data.

The card reports the last live hour. Hide it while reviewing a historical
range and refresh it on returning to live activity. Changing the selected
runtime automatically should have the same effect as switching manually.
