# How this software is made

Odal Node is developed with AI coding assistants, and that is a normal part of how the
project works. They write most of the code, tests and documentation. One maintainer,
[@LKSNDRTMLKV](https://github.com/LKSNDRTMLKV), decides what is built, reviews every
change before it is merged, and is responsible for the result.

Nobody outside the project has audited the code. These are the checks you can follow
yourself:

- **Other people's software.** CI runs `dpp-core` against independent implementations and
  test suites, listed in [CREDITS.md](CREDITS.md).
- **Tests.** Every change passes the full test suite. Fuzzing runs every night. Once a
  month, mutation testing looks for code in `dpp-core` that the tests do not cover.
- **The law.** A rule or date taken from an EU act names the article it comes from, so you
  can compare it with the Official Journal.
- **Known faults.** Defects are public issues. Vulnerabilities are published as security
  advisories once a fix is released.

## Why commits carry no AI badges

A commit message says what changed and why. AI assistants are used throughout this project,
so a `Co-Authored-By` or `Generated-By` line on each commit would add nothing a reader does
not already know from this page. We leave those lines out and keep the history short.

## Contributing with AI

AI-assisted contributions are welcome. Read, understand and test what you send. Your
sign-off makes you responsible for it, whichever tool you used.
