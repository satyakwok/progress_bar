# Security

## Supported versions

Fixes go into the newest release only.

## How to report

Do not open a public issue for a security problem. Report it here:
https://github.com/satyakwok/progress_bar/security/advisories/new

Please include:

- the version of progress_bar
- the Blood version
- a small input that shows the problem
- what happened
- what you expected

## What counts

- A label that can move the cursor, change colours or write a new line.
- Input that makes the library crash or trap.
- A broken standard error that stops the program.
- Memory that grows with the number of calls.

Text given to `print` is written as it is. Clean it yourself if it comes from
someone you do not trust.

## Bugs in Blood

Blood is pre-alpha. A bug in the compiler or in std belongs to
https://github.com/anomalyco/blood, not here.
