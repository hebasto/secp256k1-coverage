# libsecp256k1 Test Coverage

[Test coverage reports](https://hebasto.github.io/secp256k1-coverage/) for [libsecp256k1](https://github.com/bitcoin-core/secp256k1), which [aims](https://github.com/bitcoin-core/secp256k1/blob/master/CONTRIBUTING.md#coverage) to have full coverage of reachable lines and branches.

## Tools

The reports are created with GCC and Clang from [Debian](https://www.debian.org/) stable. Two tools are pinned to newer versions than Debian provides:

| Tool | Version | Report |
|:--|:--|:--|
| [gcovr](https://gcovr.com/) | 8.9 | GCC + gcov |
| [LCOV](https://github.com/linux-test-project/lcov) | 2.6 | Clang, source-based |
