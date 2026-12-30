# Blood HD Wallet

Strict absolute BIP32 path parser and hardened child index encoding, including maximum 31-bit index validation. No new cryptographic primitive is implemented.

## Installation and testing

Clone this repository, install [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), then run:

```sh
blood check
blood lint
blood test --engine vm
```

Use the package's exported functions: `parse_path(path), child_number(child)`.
See the executable examples in `lib.blood` tests. No external dependencies are required.

## Status

Working, narrowly scoped pre-alpha Blood library. See [TEST-RESULTS.txt](TEST-RESULTS.txt) for the executed compiler and VM results. Native executable tests still require Clang 16+; real external integration has not been verified.

No seed generation, BIP39 mnemonics, key derivation, signing, or secret handling. Do not use for custody.

Blood itself is pre-alpha and its upstream cryptography/TLS is unaudited. No production-funds use.

## Ecosystem

Published independently by Sami Ahmed. Related: [Blood Crypto SDK](https://github.com/SamiAhmed7777/blood-crypto-sdk), [Blood Explorer](https://github.com/SamiAhmed7777/blood-explorer), [Blood Wallet](https://github.com/SamiAhmed7777/blood-wallet), [Blood EVM](https://github.com/SamiAhmed7777/blood-evm).

## License

MIT.
