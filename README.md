# btc-composition

Bitcoin <-> Ergo contract composition.
Composes the BTC relay/tx-check reference (sigmastate-interpreter #1182)
with the amount-binding tx parser (#1180) toward an rsBTC vault.

Stage ladder:
1. rsBTC vault core predicate
2. full OTC flow (deal-message + dual spend paths)
3. token-sale via OP_RETURN

## License

Except where a file or [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) states
otherwise, original material in this repository is available under either of
the following licenses, at your option:

- [Apache License, Version 2.0](LICENSE-APACHE)
- [MIT License](LICENSE-MIT)

The corresponding SPDX license expression is `MIT OR Apache-2.0`.
