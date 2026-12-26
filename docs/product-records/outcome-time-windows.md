# Compare session activity by instant

Related to [#7174](https://github.com/vivekchand/clawmetry/issues/7174).

## Problem

A user checking the last 24 hours can miss a session at the start of the
window or see an older session at the top of the failure list. The store
compares timestamp text. A session recorded at 07:30 UTC has the same
activity time as one recorded at 13:15 in Nepal, even across a change of
calendar date elsewhere. The trend can also put a session in the wrong
period after the store has returned it.

## Requirements

1. Apply both inclusive bounds and newest-first ordering to the activity
   instant before limiting the result. Preserve the existing runtime and
   agent filters and the fallback to the start time for a missing activity
   time. Keep original timestamp strings in the result.
2. Equivalent ISO timestamps with Z, numeric offsets or different fractional
   precision must agree to the microsecond. Treat offset-free ISO activity
   as UTC as in the outcome classifier. An invalid time cannot satisfy a
   time bound or outrank a valid time.
3. Split the trend at the same instant. A session exactly on the boundary
   belongs to the current period. Keep the single daemon read, the response
   fields, the read limits and the empty and unavailable states.

## Design and limits

Compare times in DuckDB in `local_store.py`. The route in `routes/sessions.py`
and the snapshot in `sync.py` share one trend split in `outcome_classifier.py`.
Use the session start if activity is null. Keep the end-time fallback for
older daemon responses that lack the start field.

Parsing only after the limit would lose recent sessions.
Rewriting stored values would require a migration and change the original
timestamps shown to users. Leave ingestion, classification, local calendar
days, aggregation and caching policies alone.

## Checks and rollback

In `tests/test_outcome_classifier.py`, check requirements 1 and 2 with
`test_outcome_window_filters_and_orders_instants_before_limit`. Check the
missing-time fallback and requirement 3 with
`test_outcome_trends_agree_with_the_store_at_the_boundary`.
Replay recorded sessions across the
daemon and check the summary, failure list and trend. Check the cost of a
cold read on a large store because parsing adds work per row. Counts in a
historical window can change. Reverting the read changes restores the
previous behavior without touching stored rows.
