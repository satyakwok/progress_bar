# Contributing

## Before you start

For a bigger change, open an issue first, so we can agree on it. Small
fixes can go straight to a pull request.

## Setup

Use the Blood version pinned in `workspace.blood`.

Run these before you open a pull request:

```sh
blood check
blood test
blood lint
```

All three must pass. `blood lint` must report 0 findings.

## Rules

- A bug fix needs a test that fails without it.
- Keep the three capabilities. No runtime dependencies. No FFI.
- No function may fail. A broken standard error stops the drawing, not the
  program.
- After a change to the drawing, run `blood run demo.main` in a real terminal.
- Commits carry only the names of people.

## Licence

Contributions are under the MIT licence, the same as the project.

## Security

Do not report a security problem in a public issue. See
[SECURITY.md](SECURITY.md).
