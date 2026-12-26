# Do not count expired session outcomes

Follow [#7174](https://github.com/vivekchand/clawmetry/issues/7174) and the
[session count contract](unclassified-session-counts.md).

## Problem

The store already expires old process state and labels from a superseded
classifier. A read can refresh up to 200 sessions. If the refresh fails or
the read reaches that limit, Overview can still count a session as running
or stuck on the strength of a label the store no longer trusts.

## Read behavior

In `clawmetry/local_store.py`, keep every matching session in the result.
Use the existing expiration rules. A session awaiting a fresh classification
has no current outcome or confidence. Count it as unclassified until a
refresh succeeds. Keep the last classification time as history. Preserve
fresh labels, session order and the 200 attempts per read.

Apply this on fresh reads. Keep the existing cache policy. Raising the
work limit would slow down the dashboard and still leave failed refreshes
unresolved.

This changes the read result only. Do not clear the stored label, change
the classifier, or schedule extra work. A busy store may show fewer failures
and more unclassified sessions. Consumers that count labeled sessions
can report lower coverage. Reverting this read change restores the old
counts without any migration.

## Checks

Exercise failed and successful refreshes in a temporary DuckDB store.
Compare the session counts and the stored row before and after a fresh
read. Verify the work limit with an expired label just outside the first
200 candidates, and keep a current label as a control.
