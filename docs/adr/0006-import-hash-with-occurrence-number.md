# The import hash includes an occurrence number

A transaction's import hash is the SHA-256 of `date | amountCents | description | occurrence`. `occurrence` counts identical rows earlier in the same file, starting at 0. ING exports have no stable transaction ID, and a plain hash of date, amount and description would merge two genuinely separate identical purchases on one day (two coffees). The unique index on `(userId, importHash)` turns re-importing an overlapping file into a no-op.

## Consequences

The occurrence number depends on the file. If an earlier export cut off partway through a day, and a later export covers that whole day, identical rows can get different numbers. In practice an export covers whole days, so this is accepted.
