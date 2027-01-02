# libsecp256k1 Test Coverage

[Test coverage reports](https://hebasto.github.io/secp256k1-coverage/) for [libsecp256k1](https://github.com/bitcoin-core/secp256k1), which [aims](https://github.com/bitcoin-core/secp256k1/blob/master/CONTRIBUTING.md#coverage) to have full coverage of reachable lines and branches.

The reports show only the code of the library, not its tests, benchmarks or examples.

There are two reports, which are made in different ways. They count lines and branches differently, so their percentages can't be compared.

## GCC + gcov

This report follows the upstream [documentation](https://github.com/bitcoin-core/secp256k1/blob/master/CONTRIBUTING.md#coverage), which describes coverage builds with GCC and recommends gcovr for the report. A developer can therefore reproduce it locally.

It is also the only report here that shows condition coverage, which needs GCC 14 or newer.

Some functions have more than one definition. The report shows each compiled definition separately.

The drawbacks come from how gcov works:

- It measures a build without optimisation, which differs from the library that people use. For example, code that is written to avoid branches can still show branches in the report.
- It counts per line. Statements that share a line can't be told apart, and the code of a macro counts for the line that uses it.
- The numbers depend on the GCC version.

## Clang, source-based

This report is a second, independent measurement. Clang derives coverage from the structure of the source code, not from the compiled code:

- It measures a build with optimisation, like the library that people use.
- Its branches are the conditions that are written in the code.

The drawbacks:

- The upstream documentation doesn't describe this method, and it needs more tools, so it's harder to reproduce locally.
- One macro in `src/util.h` is changed before the build. Clang counts the branches of its compile-time check, half of which can never run.
- A `for` loop without a condition is shown as uncovered if its increment never runs ([#11](https://github.com/hebasto/secp256k1-coverage/issues/11)).

## Tools

The reports are created with GCC and Clang from [Debian](https://www.debian.org/) stable. Two tools are pinned to newer versions than Debian provides:

| Tool | Version | Report |
|:--|:--|:--|
| [gcovr](https://gcovr.com/) | 8.9 | GCC + gcov |
| [LCOV](https://github.com/linux-test-project/lcov) | 2.6 | Clang, source-based |
