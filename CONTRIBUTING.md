# Contributing to Git Mastery Labs

The most useful contribution is a report of something that does not match
what a demo says. Every `#` output line in a demo was produced on Git 2.56.1,
so a difference is either a real error or a difference between Git versions,
and both are worth knowing.

## Reporting an error

Open an issue with the **Error report** form. It asks for:

1. The demo (for example `15-rebasing`) and the Try it, Part or step.
2. The exact command you ran.
3. The output you got, and the output the demo shows.
4. The output of `git --version`, and your operating system.

That is enough to reproduce it. If you are not sure whether it is an error,
open the issue anyway.

## Suggesting a change

Open an issue first for anything larger than a typo, so the change can be
checked against the rest of the course. A few rules the content follows:

- A command's output shown in a demo comes from running it. Changes that
  add output say which Git version produced it.
- A claim about GitHub, a vendor tool or another platform cites the page it
  came from, or is marked unverified.
- A demo teaches what it covers and says so; it points to the demo that
  covers the rest.
- Exercises run in a scratch folder (`src/` or `practical-tmp/`) that the
  demo removes at the end, and never change your own Git settings without
  saying so first.

## Pull requests

Small fixes (a typo, a wrong path, a broken link) can go straight to a pull
request. Describe what was wrong and, for a command or its output, what you
ran and on which Git version.

By contributing you agree that your contribution is licensed under the
repository's MIT License (see `LICENSE`).