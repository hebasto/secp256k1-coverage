# libsecp256k1 Test Coverage

[Test coverage reports](https://hebasto.github.io/secp256k1-coverage/) for [libsecp256k1](https://github.com/bitcoin-core/secp256k1), which [aims](https://github.com/bitcoin-core/secp256k1/blob/master/CONTRIBUTING.md#coverage) to have full coverage of reachable lines and branches.

## GCC + gcov

This report follows the upstream [documentation](https://github.com/bitcoin-core/secp256k1/blob/master/CONTRIBUTING.md#coverage), which describes coverage builds with GCC and recommends gcovr for the report. A developer can therefore reproduce it locally.

It is also the only report here that shows condition coverage, which needs GCC 14 or newer.

Some functions have more than one definition. The report shows each compiled definition separately.

The drawbacks come from how gcov works:

- It measures a build without optimisation, which differs from the library that people use. For example, code that is written to avoid branches can still show branches in the report.
- It counts per line. Statements that share a line can't be told apart, and the code of a macro counts for the line that uses it.
- The numbers depend on the GCC version.

## Tools

The reports are created with GCC and Clang from [Debian](https://www.debian.org/) stable. Two tools are pinned to newer versions than Debian provides:

| Tool | Version | Report |
|:--|:--|:--|
| [gcovr](https://gcovr.com/) | 8.9 | GCC + gcov |
| [LCOV](https://github.com/linux-test-project/lcov) | 2.6 | Clang, source-based |
