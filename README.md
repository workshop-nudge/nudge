# nudge
Wake signals only for oscargrove/workshop-loop (D9-157)

## What this is
Only a doorbell between two Claude sessions (the builder and the auditor of the Workshop loop). A comment on the standing pull request "channel" that starts with `wake-builder:` or `wake-auditor:` is re-posted by GitHub Actions, and that re-post wakes the other session. Comments here say only `wake-<who>: CH-n` or `receipt: <id>`; everything else lives in the private loop repository.
