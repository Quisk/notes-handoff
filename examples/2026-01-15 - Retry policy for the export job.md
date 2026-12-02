---
cssclasses:
  - log-brief
obsidianUIMode: preview
---
# 2026-01-15 - Retry policy for the export job

## Needs you

- **Pick the retry ceiling**: 3 or 5 attempts. See [[#Open questions]].
- **Review the branch** `export-retry` before merge.

## Overview

The nightly export job failed twice last week on transient network errors. This session added retries with backoff and a dead-letter file for records that still fail.

## Done

- Added exponential backoff to the export client (`export-retry`, 2 commits).
- Wrote a dead-letter file for records that fail every attempt.
- Added tests for the timeout path and the dead-letter path.

## Decisions

> - **Retry only on network errors, never on 4xx responses.** ^retry-scope

- **Backoff doubles from 1s with jitter.** Fixed delays caused all workers to retry at once. ^backoff
    - Rejected: a fixed 5s delay.
- ~~**Failed records are dropped and logged.**~~ Replaced by [[#^dead-letter]].
- **Failed records go to a dead-letter file** so they can be replayed by hand. ^dead-letter

## Deviations

- ==Judgment== - Timeouts count as network errors, so they are retried. The ticket didn't say.
- *FYI* - The old `retry_count` setting is still read but ignored; removing it is a separate change.

## Open questions

- Is 3 attempts enough for the overnight window, or should it be 5?

## Next

- [x] Backoff and jitter
- [x] Dead-letter file
- [ ] Settle the retry ceiling
- [ ] Merge `export-retry`

## Test record

- 14 tests, all passing. The timeout test failed first, as expected, before the retry was added.
